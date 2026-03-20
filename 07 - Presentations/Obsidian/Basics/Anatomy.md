# App
- Electron app - boo, but means easy theming and style can be extended via CSS snippets
    - Also runs on everything
# Folders
- Folders are a representation of native filestructure
- Each note is a markdown file in the folder structure that represents the vault
- Some sidecar files for vault settings, plugins, etc
# Note
- Markdown file, using the following structure by default:
    - Filename -> title
    - Yml frontmatter -> semi-structured, typed data fields that can be queried like a database
        - Can also be used to apply settings
            - eg CSS classes property
        - Can be arrays
    - Markdown body -> actual markdown formatted notes