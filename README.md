![Rating](https://img.shields.io/jetbrains/plugin/r/stars/29404) ![Downloads](https://img.shields.io/jetbrains/plugin/d/29404) ![Version](https://img.shields.io/jetbrains/plugin/v/29404)

![A screenshot of a JetBrains IDE showing HTL template editing with autocomplete](https://plugins.jetbrains.com/files/29404/screenshot_b97e32f4-0784-488c-9d6b-751a5fef0bd8)

# AEM Integration

[AEM Integration](https://plugins.jetbrains.com/plugin/[PLUGIN_ID]-aem-integration) is a JetBrains plugin that empowers you to develop Adobe Experience Manager projects with confidence.

This repository exists as a community hub and issue tracker.

## Feedback and Support

If you have any feedback, suggestions, or issues with the plugin, please use our Github repository to report them.

- Github repository: [AEM Integration](https://github.com/ilscipio/adobe-aim-ide)
- Ilscipio Agency: [Ilscipio](https://www.ilscipio.com/en)
- AI Project: [Aivory](https://aivory.net)

## Features

### HTL (Sightly) Support
- Complete syntax highlighting for HTL templates
- Autocomplete for data-sly-* block statements
- Built-in object completion (properties, currentPage, wcmmode, etc.)
- Context option suggestions (@ context, @ i18n, @ format)
- Expression language support with ${...} syntax
- Go-to-definition for Use objects and Sling Models

### FreeMarker Support
- Full directive and expression highlighting
- Go-to-definition from ${variable} to [#assign variable]
- Structure view for macros and functions
- Code completion for directives and built-ins
- Live templates for rapid development

### Sling Models Integration
- @Model annotation recognition
- Navigation between HTL templates and model classes
- Injection annotation validation
- Line markers linking templates to models

### OSGi Configuration
- .cfg.json file support with validation
- PID completion from @Component classes
- AEMaaCS environment variable support ($[env:VAR], $[secret:VAR])
- Runmode folder detection

### Content Package Support
- filter.xml completion
- .content.xml JCR property support
- Touch UI dialog support
- sling:resourceType resolution

## Installation

You can install AEM Integration from the JetBrains Marketplace or from the IDE settings.

- **From the Marketplace**: Go to [AEM Integration](https://plugins.jetbrains.com/plugin/29404-aem-integration/) and click Install. Restart your IDE to activate the plugin.
- **From IDE settings**: Go to File > Settings > Plugins and search for "AEM Integration". Click Install and restart.

## Usage

<ol>
  <li>Install the plugin and restart your IDE</li>
  <li>Open an AEM project (Maven multi-module with ui.apps, core, etc.)</li>
  <li>The plugin automatically detects AEM project structure</li>
  <li>Open any HTL file (.htl or .html in jcr_root) - syntax highlighting is automatic</li>
  <li>Use Ctrl+Space to trigger autocomplete for data-sly-* statements</li>
  <li>Use Ctrl+Click on Use objects to navigate to Sling Models</li>
  <li>For FreeMarker files (.ftl), the same features apply</li>
</ol>

### Live Templates

Type these shortcuts and press Tab to expand:

**HTL:**
- `slyuse` - data-sly-use statement
- `slytest` - data-sly-test conditional
- `slylist` - data-sly-list iteration
- `slyresource` - data-sly-resource include

**FreeMarker:**
- `ftlif` - [#if][/#if] block
- `ftllist` - [#list][/#list] iteration
- `ftlmacro` - [#macro] definition

### Troubleshooting

- **Autocomplete not working?** Check Settings > Editor > File Types
- **HTL not detected?** Use .htl extension or place files in jcr_root folder
- **Icons not showing?** Verify file type associations are correct

## License

This is a commercial plugin. See the [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/29404-aem-integration/) for licensing options.

Special discounts available for individual developers and open source contributors.
