# Nova

A public archive of Nikita Shikhovtsev's (`elecktro1337`) personal website from 2022. The home page preserves the AdminLTE 3 layout, profile card, skills and projects sections, and portfolio timeline.

## Screenshot

![Static version of Nova showing the profile card, projects, and portfolio](docs/screenshot.png)

[Historical screenshot of the July 2024 version of Nova](https://elecktro1337.me/en/versions/2024/nova).

## Preview

Open `index.html` in a browser or run a static file server from the repository root.

```bash
python -m http.server 8000
```

Visit `http://localhost:8000`. The stylesheets and fonts are included in the repository.

## Source

The original PHP site stored its content in a database. Since the archive had no database, the public page was assembled from the original layout, with profile details, projects, and work examples drawn from [Nomad](https://github.com/elecktro1337/Nomad).

The public copy omits server configuration, the private dashboard, integrations, and archived uploads. The profile photo's metadata was removed. License notices for the stylesheets and fonts are in [`licenses/`](licenses/).
