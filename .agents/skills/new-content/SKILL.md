---
name: new-content
description: Scaffold a new blog post or project with correct Zod-validated frontmatter.
disable-model-invocation: true
---

Create a new content entry. Accepts `$ARGUMENTS` as the content type and title (e.g., `/new-content post "My New Post"` or `/new-content project "My Project"`).

## Steps

1. Parse `$ARGUMENTS` for type (`post` or `project`) and title. If missing, ask.
2. Generate a kebab-case slug from the title.
3. Read `src/content.config.ts` to confirm the current schema fields.
4. Scaffold `src/content/posts/<slug>.mdx` or `src/content/projects/<slug>.mdx` with every field the schema from step 3 requires, with `title` and today's date (`publishDate` for posts, `startDate` for projects) filled in. Leave fields only the user can supply (such as `cover`, `coverAlt`, `ogImage`, `summary` or `description`) empty and list them, since the build rejects the entry until they are set.

Note: Post `tags` are free-form strings (not validated against techRegistry).

Note: Project `tags` must exist in `src/data/techRegistry.ts`. Use `/add-tech` first if needed.

5. Open the file for the user to fill in the content.
