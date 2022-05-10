## Touchpoints

Touchpoints is a free digital survey tool provided by Technology Transformation Services (TTS) to improve the federal customer experience, so you can hear directly from real users. It’s easy to implement into the ChildCare.gov site. 

We’ve shared a Touchpoints overview [PDF] with your team so you can better understand its benefits.

### Implement Touchpoints on ChildCare.gov

To enable Touchpoints on the site (after getting PRA authorization), set `use_touchpoints: true` inside `_config.yml`. This will automatically make the default site template begin including the Touchpoints JavaScript file. Also add your form ID into `_config.yml` as `touchpoints_form_id: your_form_id`

## NetlifyCMS custom previews

A few of the collections within Netlify CMS would greatly benefit from having a custom preview created for them. Previews by default in Netlify CMS render all of the fields/widgets that are assigned to the collection, which can create busy and/or confusing-looking previews for content folks.

![The NetlifyCMS UI while editing a consumer education page with preview enabled](https://github.com/HHS/childcare-gov/blob/main/wiki/images/image109.png)

_The NetlifyCMS UI while editing a consumer education page with preview enabled_

In the screenshot above, the [Child Care Options](https://beta.childcare.gov/consumer-education/childcare-options/) page is being edited. The editor UI (left side) is showing all of the fields that are defined inside the collection as being editable. The [Consumer Education](https://beta.childcare.gov/consumer-education/) pages are special because they contain information inside their Markdown files that’s used to display data on two different pages. This leads to the potentially confusing preview you’ll see on the right side — the preview is showing values from all of the configured fields when ideally it would only render the fields that you’d see on the page that lives at the permalink. This is where custom previews are great.

The other page that gets information to display from the Child Care Options page is the Consumer Education page. The title, image, and description for the Child Care Options tile all come from the Markdown document that is being edited in the screenshot above. 

A custom preview can be created to help eliminate the confusion. The custom preview would not render the permalink, section name, sort order, Learn More description, or Learn More image because those fields represent information for another page. 

Check out the [Netlify CMS custom preview docs](https://www.netlifycms.org/docs/customization/) to get started.
