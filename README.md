# ParOlom

A Persian, responsive video gallery powered by Supabase.

## Features
- Dark RGB-inspired interface (purple, cyan, pink)
- Public video browsing, search and category filters
- Admin sign-in and admin-only upload interface
- Online playback from Supabase Storage
- 50 MiB maximum upload size

## Supabase configuration
The project uses the existing Supabase project and the browser-safe publishable key in `index.html`. Never add a service-role key to this repository.

Before admin uploads can work:
1. Create an administrator user in Supabase Authentication.
2. Set `app_metadata.role` to `admin` using a trusted server-side/admin method.
3. Ensure the database and Storage RLS policies restrict writes to that role.

The video bucket is public for playback; anyone who has a video's URL can watch it. The free Supabase plan has quotas and limits, so monitor usage and do not enable paid services without explicit approval.

## GitHub Pages
In repository Settings → Pages, select **Deploy from a branch**, choose `main` and `/(root)`, then save. Once deployment finishes, the site will be available at the Pages URL shown there.
