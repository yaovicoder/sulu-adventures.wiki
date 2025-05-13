# Enabling Headless JSON Form Submissions in Sulu CMS

## Introduction

This final article in the **Mastering Headless Dynamic Forms** series details a robust backend solution for handling JSON form submissions to `/contact.json` in Sulu CMS, as required by user stories GIVBA-7 and GIVBA-22. Built for modern JavaScript frontends, this implementation uses a custom `EventListener` with multiple validators to ensure only the contact form (`formId: 1`) is processed, providing detailed success and error messages.

## Prerequisites

- Completed [[Setting Up Dynamic Forms in Sulu CMS](https://github.com/yaovicoder/sulu-adventures/wiki/Setting-Up-Dynamic-Forms-in-Sulu-CMS)](Setting-Up-Dynamic-Forms-in-Sulu-CMS).
- Sulu CMS with FormBundle and HeadlessBundle.
- Symfony knowledge for event listeners and services.

## Why JSON?

JSON payloads are preferred for headless integrations with frameworks like React or Vue. Sulu’s default form handling doesn’t support JSON natively, and without custom logic, submissions to `/contact.json` save data but return no feedback.

## Solution: Advanced EventListener with Validators

The solution extends `SpecialFormHandler` with additional validators (`FormRequestValidator`, `FormRequestPreparator`, `FormBuilderMetadataValidator`) to handle JSON payloads robustly.

### SpecialFormHandler

```php
namespace App\EventListener;

use App\Request\JsonRequestProcessor;
use App\Services\Form\FormRequestValidator as FormValidator;
use App\Services\Form\FormRequestPreparator;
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
use Symfony\Component\HttpFoundation\Response;

class SpecialFormHandler extends BaseRequestListener
{
    protected $formBuilder;
    protected $formHandler;
    protected $eventDispatcher;
    protected $invalidSubmittedForm = false;
    private $formValidator;
    private $formPreparator;
    private $jsonProcessor;
    private $processed = false;
    private $errors = [];

    public function __construct(
        BuilderInterface $formBuilder,
        HandlerInterface $formHandler,
        FormConfigurationFactory $formConfigurationFactory,
        EventDispatcherInterface $eventDispatcher,
        FormValidator $formValidator,
        FormRequestPreparator $formPreparator,
        JsonRequestProcessor $jsonProcessor
    ) {
        parent::__construct($formBuilder, $formHandler, $formConfigurationFactory, $eventDispatcher);
        $this->formBuilder = $formBuilder;
        $this->formHandler = $formHandler;
        $this->eventDispatcher = $eventDispatcher;
        $this->formValidator = $formValidator;
        $this->formPreparator = $formPreparator;
        $this->jsonProcessor = $jsonProcessor;
    }

    public function onKernelRequest(RequestEvent $event): void
    {
        $request = $event->getRequest();
        if (!$this->formValidator->isFormApiRoute($request)) {
            parent::onKernelRequest($event);
            return;
        }

        if (!$this->shouldProcess($request)) {
            $request->attributes->set('_special_form', [
                'error' => "Your request is Unprocessable.",
                'form_id' => null
            ]);
            $this->processed = true;
            return;
        }

        if (!$this->jsonProcessor->isJsonRequest($request)) {
            $request->attributes->set('_special_form', [
                'error' => 'Only application/json content type is supported.',
                'form_id' => null,
                'error_code' => Response::HTTP_UNSUPPORTED_MEDIA_TYPE
            ]);
            $this->processed = true;
            return;
        }

        try {
            $request = $this->formPreparator->prepareFormRequest($request);
            $form = $this->formBuilder->buildByRequest($request);
            if (!$form) {
                $request->attributes->set('_special_form', [
                    'error' => 'Form could not be built.',
                    'details' => 'Check formBuilder parameters and ensure all required fields are valid.',
                    'form_id' => null
                ]);
                $this->processed = true;
                return;
            }

            $formEntity = $form->getConfig()->getOption('formEntity');
            if (!$this->formValidator->isRegisteredForm($formEntity->getId())) {
                return;
            }

            if (!$form->isValid()) {
                $this->invalidSubmittedForm = true;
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
                'form_id' => isset($formEntity) ? $formEntity->getId() : null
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
        $formType = isset($formData['form_id']) && !is_null($formData['form_id'])
            ? $this->formValidator->getFormType($formData['form_id'])
            : "Undefined";

        if (isset($formData['errors'])) {
            $event->setResponse(new JsonResponse([
                'success' => false,
                'errors' => $formData['errors'],
                'form_type' => $formType,
            ], Response::HTTP_BAD_REQUEST));
        } elseif (isset($formData['error'])) {
            $event->setResponse(new JsonResponse([
                'success' => false,
                'error' => $formData['error'],
                'form_type' => $formType,
            ], isset($formData['error_code']) ? $formData['error_code'] : Response::HTTP_INTERNAL_SERVER_ERROR));
        } elseif (isset($formData['success'])) {
            $event->setResponse(new JsonResponse([
                'success' => true,
                'message' => $formData['message'],
                'form_type' => $formType,
            ], Response::HTTP_CREATED));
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

### FormRequestValidator

```php
namespace App\Services\Form;

use App\Request\JsonRequestProcessor;
use Symfony\Component\HttpFoundation\Request;

class FormRequestValidator
{
    private const REGISTERED_FORMS = [
        1 => 'contact_form',
    ];

    private const SPECIAL_FORM_ROUTES = [
        '/contact.json',
    ];

    private JsonRequestProcessor $jsonProcessor;
    private FormBuilderMetadataValidator $metadataValidator;

    public function __construct(
        JsonRequestProcessor $jsonProcessor,
        FormBuilderMetadataValidator $metadataValidator
    ) {
        $this->jsonProcessor = $jsonProcessor;
        $this->metadataValidator = $metadataValidator;
    }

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
            $content = json_decode($request->getContent(), true);
            if (json_last_error() !== JSON_ERROR_NONE) {
                return false;
            }
            foreach ($content as $key => $data) {
                if (str_starts_with($key, 'dynamic_form_') &&
                    isset($data['formId']) &&
                    $this->isRegisteredForm((int)$data['formId'])) {
                    return true;
                }
            }
            return false;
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

    public function validateFormData(array $data): array
    {
        $formKey = array_key_first($data);
        if (!$formKey || !isset($data[$formKey]) || !str_starts_with($formKey, 'dynamic_form_')) {
            throw new \InvalidArgumentException('Invalid form data structure.');
        }
        $formData = $data[$formKey];
        $this->metadataValidator->validateRequiredBuilderFields($formData);
        return [$formKey, $formData];
    }
}
```

### FormRequestPreparator

```php
namespace App\Services\Form;

use App\Request\JsonRequestProcessor;
use Symfony\Component\HttpFoundation\Request;

class FormRequestPreparator
{
    private JsonRequestProcessor $jsonProcessor;
    private FormRequestValidator $validator;

    public function __construct(
        JsonRequestProcessor $jsonProcessor,
        FormRequestValidator $validator
    ) {
        $this->jsonProcessor = $jsonProcessor;
        $this->validator = $validator;
    }

    public function prepareFormRequest(Request $request): Request
    {
        $data = $this->jsonProcessor->decodeJsonRequest($request);
        [$formKey, $formData] = $this->validator->validateFormData($data);

        $formData['formId'] = (string) $formData['formId'];
        $formData['formName'] = (string) $formData['formName'];
        $formData['type'] = (string) $formData['type'];
        $formData['typeId'] = (string) $formData['typeId'];
        $formData['checksum'] = (string) $formData['checksum'];
        $formData['locale'] = (string) ($formData['locale'] ?? $request->getLocale());

        return $this->mergeFormDataIntoRequest($request, $formKey, $formData);
    }

    public function mergeFormDataIntoRequest(Request $request, string $formKey, array $formData): Request
    {
        $request->request->set($formKey, $formData);
        return $request;
    }
}
```

### FormBuilderMetadataValidator

```php
namespace App\Services\Form;

use InvalidArgumentException;

class FormBuilderMetadataValidator
{
    private array $requiredFields;

    public function __construct(array $requiredFields = [
        'formId',
        'formName',
        'type',
        'typeId',
        'checksum',
    ]) {
        $this->requiredFields = $requiredFields;
    }

    public function validateRequiredBuilderFields(array $data): void
    {
        foreach ($this->requiredFields as $field) {
            if (!isset($data[$field]) || $data[$field] === '') {
                throw new InvalidArgumentException("Missing or empty required form builder field: $field");
            }
        }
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
            - '@App\Services\Form\FormRequestValidator'
            - '@App\Services\Form\FormRequestPreparator'
            - '@App\Request\JsonRequestProcessor'
        tags:
            - { name: kernel.event_listener, event: kernel.request, method: onKernelRequest, priority: 0 }
            - { name: kernel.event_listener, event: kernel.response, method: onKernelResponse, priority: 0 }
    App\Services\Form\FormRequestValidator: ~
    App\Services\Form\FormRequestPreparator: ~
    App\Services\Form\FormBuilderMetadataValidator: ~
```

### Example JSON Submission

```json
{
    "dynamic_form_contact1": {
        "formId": "1",
        "formName": "form_contact",
        "type": "contact",
        "typeId": "1",
        "checksum": "abc123",
        "locale": "en",
        "name": "John Doe",
        "email": "john@example.com",
        "message": "Hello, I have a question!"
    }
}
```

```bash
curl -X POST http://your-site/contact.json \
-H "Content-Type: application/json" \
-d @payload.json
```

**Success Response** (HTTP 201):

```json
{
    "success": true,
    "message": "Thank you for contacting us!",
    "form_type": "contact_form"
}
```

**Error Response** (HTTP 400):

```json
{
    "success": false,
    "errors": {
        "email": "The email field is required."
    },
    "form_type": "contact_form"
}
```

## Lessons Learned

- **Event Priority**: Setting `priority: 0` ensured compatibility with Sulu’s listeners.
- **Validators**: The suite of validators (`FormRequestValidator`, `FormRequestPreparator`, `JsonRequestProcessor`) ensured robust JSON handling.
- **Sulu Limitations**: Native JSON support is absent, requiring custom logic.
- **Documentation Gaps**: Months of research highlighted the need for community-driven guides.

## Conclusion

This solution enables headless JSON form submissions, empowering frontend developers with flexible, modern integrations while preserving Sulu’s default handling for other forms.