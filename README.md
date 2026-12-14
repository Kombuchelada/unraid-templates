# Unraid templates

Community Applications templates for apps by [Kombuchelada](https://github.com/Kombuchelada).

| App | What it is | Support |
| --- | --- | --- |
| [Altarwatch](https://github.com/Kombuchelada/altarwatch) | A status page for an Enshrouded dedicated server | [Forum thread](https://forums.unraid.net/topic/201612-support-altarwatch-a-status-page-for-your-enshrouded-server/) |

Install from the **Apps** tab by searching for the app's name. To add a template by hand,
copy its XML from [`templates/`](templates) into `/boot/config/plugins/dockerMan/templates-user/`
on the Unraid server, then pick it under **Docker → Add Container**.

## Layout

- `ca_profile.xml`: the profile Community Applications shows for this repository.
- `templates/`: one Docker template per app. Each template's `TemplateURL` is its own raw address here.
- `images/`: app icons, referenced by raw address from the templates.

Community Applications re-reads this repository on its own schedule, so a change merged
here reaches users without a new submission.

## License

[MIT](LICENSE)
