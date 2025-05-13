# Handling Form Submissions with x-www-form-urlencoded in Sulu CMS

## Introduction

This article, part of the **Mastering Headless Dynamic Forms** series, explains how to handle Sulu dynamic form submissions using the default `x-www-form-urlencoded` format, with a custom `EventListener` to provide success and error messages. This is ideal for projects where JSON payloads aren’t required, offering a simpler implementation than the JSON-based solution.

## Prerequisites

- Completed [[Setting Up Dynamic Forms in Sulu CMS](https://github.com/yaovicoder/sulu-adventures/wiki/Setting-Up-Dynamic-Forms-in-Sulu-CMS)](Setting-Up-Dynamic-Forms-in-Sulu-CMS).
- Sulu CMS with FormBundle and HeadlessBundle.
- Basic Symfony knowledge.

## Default Submission Behavior

Without custom handling, POST requests to `/contact` with `x-www-form-urlencoded` data (e.g., `formId=1&name=John&email=john@example.com&message=Hello`) are saved to the database (viewable at **Forms > Dynamic Form > Data**). However, Sulu returns no success or error messages, which is problematic for frontend feedback.

## Solution: Custom EventListener

To address this, I implemented a `SpecialFormHandler` that extends Sulu’s `RequestListener`, overriding `onKernelRequest()` and `onKernelResponse()` to process submissions and return JSON responses with success or error details.

### SpecialFormHandler

```php
namespace App\EventListener;

use App\Services\Form\CustomRequestValidator as RequestValidator;
use Sulu\Bundle\FormBundle\Configuration\FormConfigurationFactory;
use Sulu\Bundle\FormBundle\Entity\Dynamic;
use Sulu\Bundle\FormBundle\Event\RequestListener as BaseRequestListener;
use Sulu\Bundle\FormBundle\Form\BuilderInterface;
use Sulu\Bundle\FormBundle\Form\HandlerInterface;
use Symfony\Component\EventDispatcher\EventDispatcherInterface;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpKernel\Event\RequestEvent;
use Symfony\Component\HttpKernel\Event\ResponseEvent;

class SpecialFormHandler extends BaseRequestListener
{
    protected $formBuilder;
    protected $formHandler;
    protected $eventDispatcher;
    private $formValidator;
    private $processed = false;
    private $errors = [];

    public function __construct(
        BuilderInterface $formBuilder,
        HandlerInterface $formHandler,
        FormConfigurationFactory $formConfigurationFactory,
        EventDispatcherInterface $eventDispatcher,
        RequestValidator $formValidator
    ) {
        parent::__construct($formBuilder, $formHandler, $formConfigurationFactory, $eventDispatcher);
        $this->formValidator = $formValidator;
    }

    public function onKernelRequest(RequestEvent $event): void
    {
        $request = $event->getRequest();
        if (!$this->shouldProcess($request)) {
            parent::onKernelRequest($event);
            return;
        }

        try {
            $form = $this->formBuilder->buildByRequest($request);
            if (!$form || !$form->isSubmitted()) {
                return;
            }

            $formEntity = $form->getConfig()->getOption('formEntity');
            if (!$this->formValidator->isRegisteredForm($formEntity->getId())) {
                return;
            }

            if (!$form->isValid()) {
                $request->attributes->set('_special_form', [
                    'errors' => $this->getFormErrors($form),
                    'form_id' => $formEntity->getId()
                ]);
                $this->processed = true;
                return;
            }

            /** @var Dynamic $dynamic */
            $dynamic = $form->getData();
            $locale = $dynamic->getLocale() ?? 'en';
            $configuration = $this->formConfigurationFactory->buildByDynamic($dynamic);
            $dynamic->setLocale($locale);

            if ($this->formHandler->handle($form, $configuration)) {
                $translation = $formEntity->getTranslation($locale);
                $request->attributes->set('_special_form', [
                    'success' => true,
                    'message' => $translation->getSuccessText() ?? 'Thank you for your submission!',
                    'form_id' => $formEntity->getId()
                ]);
                $this->processed = true;
            }
        } catch (\Exception $e) {
            $request->attributes->set('_special_form', [
                'error' => $e->getMessage(),
                'form_id' => isset($formEntity) ? $formEntity->getId(): null
            ]);
            $this->processed = true;
        }
    }

    public function onKernelResponse(ResponseEvent $event): void
    {
        if (!$this->processed) {
            return;
        }

        $request = $event->getRequest();
        $formData = $request->attributes->get('_special_form');

        if (isset($formData['errors'])) {
            $event->setResponse(new JsonResponse([
                'success' => false,
                'form_type' => $this->formValidator->getFormType($formData['form_id']),
                'errors' => $formData['errors']
            ], 400));
        } elseif (isset($formData['error'])) {
            $event->setResponse(new JsonResponse([
                'success' => false,
                'form_type' => $this->formValidator->getFormType($formData['form_id']),
                'error' => 'Form processing failed',
                'details' => $formData['error']
            ], 500));
        } elseif (isset($formData['success'])) {
            $event->setResponse(new JsonResponse([
                'success' => true,
                'form_type' => $this->formValidator->getFormType($formData['form_id']),
                'message' => $formData['message'],
            ], 201));
        }
    }

    private function shouldProcess(Request $request): bool
    {
        return $request->isMethod('POST') && $this->formValidator->isSpecialFormRequest($request);
    }

    private function getFormErrors($form): array
    {
        $errors = [];
        foreach ($form->getErrors(true) as $error) {
            $origin = $error->getOrigin();
            $errors[$origin ? $origin->getName() : '_global'] = $error->getMessage();
        }
        return $errors;
    }
}
```

### CustomRequestValidator

```php
namespace App\Services\Form;

use Symfony\Component\HttpFoundation\Request;

class CustomRequestValidator
{
    private const REGISTERED_FORMS = [
        1 => 'contact_form',
    ];

    private const SPECIAL_FORM_ROUTES = [
        '/contact',
    ];

    public function isSpecialFormRequest(Request $request): bool
    {
        return $this->isFormApiRoute($request) || $this->containsRegisteredFormId($request);
    }

    public function isFormApiRoute(Request $request): bool
    {
        if (!$request->isMethod('POST')) {
            return false;
        }
        $currentPath = $request->getPathInfo();
        foreach (self::SPECIAL_FORM_ROUTES as $route) {
            if (str_starts_with($currentPath, $route)) {
                return true;
            }
        }
        return false;
    }

    public function containsRegisteredFormId(Request $request): bool
    {
        try {
            $formId = (int) $request->request->get('formId');
            return $this->isRegisteredForm($formId);
        } catch (\Exception $e) {
            return false;
        }
    }

    public function isRegisteredForm(int $formId): bool
    {
        return isset(self::REGISTERED_FORMS[$formId]);
    }

    public function getFormType(int $formId): ?string
    {
        return self::REGISTERED_FORMS[$formId] ?? null;
    }
}
```

### Service Configuration

```yaml
services:
    App\EventListener\SpecialFormHandler:
        arguments:
            - '@sulu_form.builder'
            - '@sulu_form.handler'
            - '@Sulu\Bundle\FormBundle\Configuration\FormConfigurationFactory'
            - '@event_dispatcher'
            - '@App\Services\Form\CustomRequestValidator'
        tags:
            - { name: kernel.event_listener, event: kernel.request, method: onKernelRequest, priority: 0 }
            - { name: kernel.event_listener, event: kernel.response, method: onKernelResponse, priority: 0 }
```

### Example Submission

```bash
curl -X POST http://your-site/contact \
-H "Content-Type: application/x-www-form-urlencoded" \
-d "formId=1&name=John&email=john@example.com&message=Hello"
```

**Success Response** (HTTP 201):

```json
{
    "success": true,
    "form_type": "contact_form",
    "message": "Thank you for contacting us!"
}
```

**Error Response** (HTTP 400):

```json
{
    "success": false,
    "form_type": "contact_form",
    "errors": {
        "email": "The email field is required."
    }
}
```

## When to Use

Choose this approach if your frontend can use `x-www-form-urlencoded` and doesn’t require JSON payloads. It’s simpler than the JSON solution, requiring fewer validators.

## Next Steps

For JSON-based submissions, see [[Enabling Headless JSON Form Submissions](https://github.com/yaovicoder/sulu-adventures/wiki/Enabling-Headless-JSON-Form-Submissions)](Enabling-Headless-JSON-Form-Submissions).