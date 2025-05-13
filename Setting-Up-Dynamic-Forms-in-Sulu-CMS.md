# Setting Up Dynamic Forms in Sulu CMS

## Introduction

This article is the first in the **Mastering Headless Dynamic Forms** series, detailing how to create a dynamic form in Sulu CMS, set up a page template, and prepare for form submissions. As a backend developer, I struggled with Sulu’s sparse documentation, and this guide aims to streamline the process for others. By the end, you’ll have a contact form accessible via `/contact`, ready for submissions.

## Prerequisites

- Sulu CMS installed with the FormBundle and HeadlessBundle.
- Admin access to the Sulu Admin UI.
- Basic familiarity with Symfony and Sulu’s structure.

## Step 1: Create the Form in Sulu Admin UI

1. Log in to the Sulu Admin UI (e.g., `http://your-site/admin`).
2. Navigate to **Forms** in the left sidebar.
3. Click **Add Form** or the **+** button.
4. Configure the form:
  - **Title**: “Contact Form”
  - **Name**: `form_contact`
  - **Fields**:
    - Add a **Text** field: Name: `name`, Label: “Name”, Required: Yes
    - Add an **Email** field: Name: `email`, Label: “Email”, Required: Yes
    - Add a **Textarea** field: Name: `message`, Label: “Message”, Required: Yes
  - **Success Text**: Enter a default message, e.g., “Thank you for contacting us!” (can be customized per locale).
5. Save the form. Note the **Form ID** (e.g., `1`) displayed in the form details or URL.

## Step 2: Create a Page Template

Sulu requires a template to render the form on a page. Create a template file in `config/templates/pages`.

1. Create a file named `contact.xml` in `config/templates/pages`:
  
  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <template xmlns="http://schemas.sulu.io/template/template"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:schemaLocation="http://schemas.sulu.io/template/template http://schemas.sulu.io/template/template-1.0.xsd">
      <key>contact</key>
      <view>contact</view>
      <controller>Sulu\Bundle\HeadlessBundle\Controller\HeadlessWebsiteController::indexAction</controller>
      <cacheLifetime>86400</cacheLifetime>
      <meta>
          <title lang="en">Contact</title>
      </meta>
      <properties>
          <property name="title" type="text_line" mandatory="true">
              <meta>
                  <title lang="en">Title</title>
              </meta>
          </property>
          <property name="form" type="form_select" mandatory="true">
              <meta>
                  <title lang="en">Contact Form</title>
              </meta>
              <params>
                  <param name="form" value="form_contact"/>
              </params>
          </property>
      </properties>
  </template>
  ```

2. Ensure the `view` (`contact`) points to a Twig template (e.g., `templates/pages/headless.html.twig`) if custom rendering is needed. For simplicity, Sulu’s default form rendering can be used.
Create a file named `headless.html.twig` in `templates/pages`:

```html
<!doctype html>
<html lang="{{ app.request.locale }}">
<head>
    <title>Preview</title>
    <style>
        body {
            margin: 0;
        }

        #application-frame {
            border: 0;
            position: absolute;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
        }
    </style>
</head>
<body>
{% if app.request.attributes.get('preview') %}
    <iframe id="application-frame" src="{{ gb_front_domain }}/"></iframe>
{% endif %}

{% block content %}
    {% if app.request.attributes.get('preview') %}
        <script>
            var frame = document.getElementById('application-frame');

            frame.onload = function() {
                frame.contentWindow.postMessage({{ headless|json_encode|raw }}, '*'); // TODO * should be replaced by correct origin
            }
        </script>
    {% endif %}
{% endblock %}
</body>
</html>

``` 
  
## Step 3: Create a Page in Sulu Admin UI

1. In the Sulu Admin UI, navigate to **Pages** in the sidebar.
2. Click **Add Page** or the **+** button at the root level.
3. Select the **Contact** template (based on `contact.xml`).
4. Configure the page:
  - **Title**: “Contact”
  - **URL**: `/contact`
  - **Form**: Select “Contact Form” (ensures the form is linked to the page).
5. Save and publish the page.

## Step 4: Fetch Form Details

To integrate the form in the frontend, you need its fields and ID.

1. Send a **GET** request to the page URL:
  
  ```bash
  curl http://your-site/contact
  ```
  
  Or open `/contact` in a browser and inspect the form HTML.
2. Alternatively, use Postman to query `/contact` with a GET request. The response includes form metadata (just for example):
  - **formId**: `1`
  - **formName**: `form_contact`
  - **type**: `page`
  - **locale**: `en`
  - **typeId**: An UUID (e.g., `0eb18a55-138e-...`).
  - **checksum**: A unique value for form validation (e.g., `YI4383LbkJXk/PliZ9I2lJPTZ4FLHotBfqYWCyuSMi8tRTgQTppACJnTUw....`).
  - **Fields**: `name`, `email`, `message`
3. Note these details for frontend submissions.

## Default Behavior

With the form and page set up, you can submit data to `/contact` (or `/contact.json` for JSON context) using a POST request. Sulu saves the data to the database, accessible via **Forms > Dynamic Form > Data** in the Admin UI. However, without custom handling, Sulu provides **no success or error messages** in the response, which is a limitation for headless integrations.

## Next Steps

Depending on your frontend requirements, choose the appropriate submission method:

- If **x-www-form-urlencoded** is sufficient, proceed to [[Handling Form Submissions with x-www-form-urlencoded](https://github.com/yaovicoder/sulu-adventures/wiki/Handling-Form-Submissions-with-x-www-form-urlencoded)](Handling-Form-Submissions-with-x-www-form-urlencoded).
- For **JSON payloads**, see [[Enabling Headless JSON Form Submissions](https://github.com/yaovicoder/sulu-adventures/wiki/Enabling-Headless-JSON-Form-Submissions)](Enabling-Headless-JSON-Form-Submissions).
  ```
  
