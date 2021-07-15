Steve has three menu positions controlled using [Jekyll data files](https://jekyllrb.com/docs/datafiles/):

- `_data/menu.yml` &mdash; The main menu, above the website content.
- `_data/social.yml` &mdash; The social menu, in the website sidebar.
- `_data/links.yml` &mdash; And a third menu at the bottom of your website's footer.

Create the respective data file for the menu you want to use. Menus are a YAML List with the following structure:

```yaml
- title: "About this site" # The item title
  url: "/about/" # The item URL or path
  external: true # Optional, if the link points to an external resource.
  color: "#336699" # Only on `_data/menu.yml`, the background color of this menu item.
  icon: "<svg ...>" # Only on `_data/social.yml`, the SVG icon markup for this item -- get one in <https://simpleicons.org>
```