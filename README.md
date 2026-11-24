# MangaPixer Unraid templates

Unraid [Community Applications](https://docs.unraid.net/community-applications/) templates for
[MangaPixer](https://mangapixer.com/), a self-hosted, folder-native comic and manga server ([GitHub](https://github.com/dixit92/mangapixer)).

| File | Purpose |
|---|---|
| `templates/mangapixer.xml` | The Docker template for `ghcr.io/dixit92/mangapixer` |
| `ca_profile.xml` | Repository profile shown in Community Applications |
| `icon.png` | Repository and app icon |

## Installing

Search for **MangaPixer** in the Unraid **Apps** tab and click **Install**.

If you prefer not to use Community Applications, you can add the same template manually from the Unraid terminal:

```bash
wget -O /boot/config/plugins/dockerMan/templates-user/my-mangapixer.xml \
  https://raw.githubusercontent.com/dixit92/unraid-templates/main/templates/mangapixer.xml
```

Then go to **Docker** > **Add Container** and pick **mangapixer** from the Template list. Full instructions:
[Install on Unraid](https://mangapixer.com/install-unraid/).

## Support

Ask in the [Unraid forum support thread](https://forums.unraid.net/topic/200672-support-dixit92-mangapixer-folder-native-comic-manga-server/), or open an issue on the [MangaPixer repository](https://github.com/dixit92/mangapixer/issues).

## Maintaining this repository

- Keep `TemplateURL` in each template pointed at its own raw URL in this repository.
- After changing a template, run **Validate** and **Scan** at <https://ca.unraid.net/submit>.
- The template tracks the `latest` image tag (also mirrored to Docker Hub so Community Applications reports the latest update time). Update `<Changes>`, `<Date>`, and `<Overview>` as needed for new releases.
