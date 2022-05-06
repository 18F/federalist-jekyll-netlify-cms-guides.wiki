The following are available features that require development collaboration. We recommend enabling these features based on your future workflow.

## Nested collections

https://www.netlifycms.org/docs/collection-types#nested-collections-beta 

Each collection displays in the left sidebar of the **Content** page. 

Nested collections is a Netlify beta feature that allows a folder collection to show a nested structure of entries and edit the locations of the entries. This feature is useful when you have a complex folder structure and may not want to create separate collections for every directory. As it is in beta, please use it with discretion.

## Custom roles

https://github.com/HHS/childcare-gov/settings/role_details

In addition to adding roles and managing permissions, GitHub allows you to create custom roles. This feature allows you to customize views and actions granted to members and teams in your organization. 

## Open authoring

https://www.netlifycms.org/docs/open-authoring/

On the **Editorial Workflow** screen, the normal three columns are replaced by two columns instead — **Draft** and **Ready to Review**. Once you’re ready to submit your changes, you can move the card into the **Ready to Review** column to create a pull request. Open authoring users _cannot publish_ entries through the CMS. This allows users to contribute changes without having **write access** to the repository.

## Custom real-time preview

https://www.netlifycms.org/docs/customization/

Netlify CMS allows developers to register a custom CSS stylesheet and HTML template with a collection. Exposing these to the preview pane allows content managers to see their content changes in real-time – just as they would appear on a published page.

## Custom widgets

https://www.netlifycms.org/docs/custom-widgets/

Ideally, developers can convert Kramdown styles into custom What You See Is What You Get (WYSIWYG) widgets. This would allow a content manager to choose between an external link and a normal link without using any code. 

## i18n Support

https://www.netlifycms.org/docs/beta-features/#i18n-support 

The CMS can provide a side-by-side interface for authoring content in multiple languages. Configuring the CMS for internationalization (i18n) support requires top level configuration, collection level configuration, and field level configuration.

## Image widget file size

https://www.netlifycms.org/docs/beta-features#image-widget-file-size-limit 

You can set a limit as to what the maximum file size of a file is that users can upload directly into an image field.

## Collection media folders

https://www.netlifycms.org/docs/beta-features/#folder-collections-media-and-public-folder

By default, the CMS stores media files for all collections under a global media_folder directory as specified in the configuration. However, developers can configure media files to be saved in the same directory as the entry, and the image field can be populated with the relative path to the image.
