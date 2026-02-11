# VLC Streaming Guide - MkDocs Project

A beautiful, easy-to-maintain documentation site for VLC network streaming using MkDocs.

## Project Structure

```
vlc-streaming-mkdocs/
├── mkdocs.yml              # MkDocs configuration
├── docs/                   # Documentation files
│   ├── index.md           # Home page
│   ├── troubleshooting.md # Troubleshooting guide
│   ├── resources.md       # Additional resources
│   ├── images/            # Place your screenshots here
│   │   ├── OpenNetworkStream.png
│   │   ├── Details.png
│   │   ├── NetworkURL.png
│   │   └── Transcoding.png
│   └── setup/             # Setup guide sections
│       ├── prerequisites.md
│       ├── installation.md
│       ├── server-setup.md
│       ├── find-ip.md
│       └── client-connect.md
└── README.md              # This file
```

## Getting Started

### 1. Install MkDocs

```bash
pip install mkdocs mkdocs-material
```

### 2. Add Your Screenshots

Place your PNG screenshots in the `docs/images/` folder:
- OpenNetworkStream.png
- Details.png
- NetworkURL.png
- Transcoding.png

### 3. Preview the Site Locally

```bash
mkdocs serve
```

Then open your browser to: `http://localhost:8000`

The site will auto-refresh when you edit files.

### 4. Build for Deployment

```bash
mkdocs build
```

This creates a `site/` folder with the complete HTML documentation ready to deploy.

## Editing Content

### Add a New Page

1. Create a new `.md` file in the appropriate folder
2. Add it to `mkdocs.yml` under the `nav:` section
3. Run `mkdocs serve` to see the changes

### Edit Existing Pages

1. Edit the `.md` files in the `docs/` folder
2. Save the file
3. Your browser should auto-refresh to show changes

### Markdown Syntax

Standard Markdown is supported:

```markdown
# Heading 1
## Heading 2
### Heading 3

**Bold text**
*Italic text*

[Link text](https://example.com)
![Image alt text](../images/example.png)

- Bullet list
- Item 2

1. Numbered list
2. Item 2

```

### Advanced Features (Material Theme)

Code blocks with syntax highlighting:
````
```python
print("Hello World")
```
````

Admonitions (note boxes):
```
!!! note
    This is a note
    
!!! warning
    This is a warning
    
!!! tip
    This is a helpful tip
```

Tabs:
```
=== "Tab 1"
    Content for tab 1

=== "Tab 2"
    Content for tab 2
```

## Configuration

Edit `mkdocs.yml` to customize:

- **Site name:** Change the title
- **Navigation:** Add/remove pages in `nav:` section
- **Theme:** Already set to "material" (looks great!)
- **Colors:** Add custom CSS in theme section

### Example Customization

```yaml
site_name: My Custom VLC Guide
theme:
  name: material
  primary_color: orange  # Match VLC's orange!
  palette:
    - scheme: light
      primary: orange
```

## Deployment Options

### GitHub Pages (Free)

1. Push your project to GitHub
2. In repo settings, enable GitHub Pages
3. Set source to `main` branch `/docs` folder
4. Your site appears at: `username.github.io/repo-name`

### Netlify (Free)

1. Push project to GitHub
2. Connect GitHub to Netlify
3. Set build command: `mkdocs build`
4. Set publish directory: `site`
5. Deploy!

### Traditional Web Server

1. Run `mkdocs build`
2. Upload the `site/` folder contents to your web server
3. Access via your domain

## Tips & Best Practices

### Writing Docs

- Keep sections focused and short
- Use clear headings
- Include examples for complex topics
- Add screenshots where helpful
- Link between related pages

### Organization

- Group related content in folders
- Use consistent naming (lowercase, hyphens)
- Keep the nav structure simple and intuitive
- Add new pages to nav when you add them

### Maintenance

- Keep screenshots up to date
- Review docs regularly for accuracy
- Fix broken links
- Update version numbers when VLC versions change

## Customization Ideas

### Add Custom CSS

Create `docs/stylesheets/custom.css` and add to `mkdocs.yml`:

```yaml
extra_css:
  - stylesheets/custom.css
```

### Add Favicon

Place an icon file in `docs/` folder and add:

```yaml
theme:
  favicon: images/vlc-icon.png
```

### Add Google Analytics

```yaml
extra:
  analytics:
    provider: google
    property: UA-XXXXXXXX-X
```

## Troubleshooting

### Port Already in Use

If port 8000 is busy:
```bash
mkdocs serve -a 127.0.0.1:8001
```

Then visit: `http://localhost:8001`

### Images Not Showing

- Verify image files are in `docs/images/`
- Check image paths in Markdown: `![alt](../images/filename.png)`
- Make sure filenames match exactly (case-sensitive on Linux)

### Navigation Not Showing New Pages

- Restart `mkdocs serve`
- Verify page is listed in `mkdocs.yml` under `nav:`
- Check file extension is `.md`

## Resources

- [MkDocs Documentation](https://www.mkdocs.org/)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- [Markdown Guide](https://www.markdownguide.org/)

## License

This documentation is free to use and modify. VLC is open-source software under the GPLv2 license.

---

**Made with Quadeer Tech + Material Theme**

Easy to maintain, beautiful to read, and simple to deploy!
