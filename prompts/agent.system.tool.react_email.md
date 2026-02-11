### react_email:

Create beautiful, responsive HTML emails using React components with React Email. Build transactional emails with modern components, support internationalization, and integrate with email service providers.

#### What the tool can do
* Scaffold new React Email projects
* Create email template files with React components
* Start the development preview server
* Render email templates to HTML
* List existing email templates
* Install project dependencies

#### Arguments
* `action` (string, required) - The action to perform:
  - `scaffold` - Create a new React Email project
  - `create_template` - Create a new email template file
  - `start_dev` - Get instructions to start the dev server
  - `render` - Render an email template to HTML
  - `list_templates` - List all email templates
  - `install_deps` - Install project dependencies

#### Scaffold a new project
```
{
  "thoughts": ["I need to create a new React Email project..."],
  "headline": "Creating React Email project",
  "tool_name": "react_email",
  "tool_args": {
    "action": "scaffold",
    "project_path": "./my-email-project",
    "package_manager": "npm"
  }
}
```

#### Create an email template
```
{
  "thoughts": ["I need to create a welcome email template..."],
  "headline": "Creating welcome email template",
  "tool_name": "react_email",
  "tool_args": {
    "action": "create_template",
    "project_path": "./my-email-project",
    "template_name": "welcome-email",
    "template_code": "import { Html, Head, Body, Container, Heading, Text, Button, Tailwind, pixelBasedPreset } from '@react-email/components';\n\nexport default function WelcomeEmail({ name }) {\n  return (\n    <Html lang=\"en\">\n      <Tailwind config={{ presets: [pixelBasedPreset] }}>\n        <Head />\n        <Body className=\"bg-gray-100 font-sans\">\n          <Container className=\"max-w-xl mx-auto p-5\">\n            <Heading className=\"text-2xl text-gray-800\">Welcome!</Heading>\n            <Text className=\"text-base text-gray-800\">Hi {name}, thanks for signing up!</Text>\n            <Button href=\"https://example.com\" className=\"bg-blue-600 text-white px-5 py-3 rounded\">Get Started</Button>\n          </Container>\n        </Body>\n      </Tailwind>\n    </Html>\n  );\n}"
  }
}
```

#### Install dependencies
```
{
  "thoughts": ["I need to install the project dependencies..."],
  "headline": "Installing dependencies",
  "tool_name": "react_email",
  "tool_args": {
    "action": "install_deps",
    "project_path": "./my-email-project",
    "package_manager": "npm"
  }
}
```

#### Start development server
```
{
  "thoughts": ["I need to start the preview server..."],
  "headline": "Starting dev server",
  "tool_name": "react_email",
  "tool_args": {
    "action": "start_dev",
    "project_path": "./my-email-project",
    "port": "3000"
  }
}
```

#### List templates
```
{
  "thoughts": ["I need to see what templates exist..."],
  "headline": "Listing email templates",
  "tool_name": "react_email",
  "tool_args": {
    "action": "list_templates",
    "project_path": "./my-email-project"
  }
}
```

#### Render template to HTML
```
{
  "thoughts": ["I need to render the email to HTML..."],
  "headline": "Rendering email template",
  "tool_name": "react_email",
  "tool_args": {
    "action": "render",
    "project_path": "./my-email-project",
    "template_path": "./my-email-project/emails/welcome-email.tsx"
  }
}
```

#### Notes
1. React Email uses React components to build email templates
2. Always use the `Tailwind` component with `pixelBasedPreset` for styling
3. Email clients don't support flexbox/grid - use table-based layouts (Row/Column components)
4. Email clients don't support media queries or dark mode selectors
5. Never use SVG or WEBP images - they have rendering issues in email clients
6. Use absolute URLs for images hosted on a CDN
7. Keep email file size under 102KB to avoid Gmail clipping
8. Test emails across Gmail, Outlook, Apple Mail, and Yahoo Mail
