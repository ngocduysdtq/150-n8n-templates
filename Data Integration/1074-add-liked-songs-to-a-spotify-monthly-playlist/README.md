# Add liked Spotify tracks to a monthly playlist

This workflow reads recently liked tracks from Spotify, records track and
playlist details in NocoDB, creates a playlist for the current month when
needed, and adds tracks that are not already in that playlist.

## Requirements and setup

- Spotify OAuth credentials in n8n with permissions to read the user's saved
  tracks and playlists and to create/update playlists.
- A NocoDB API token and tables for playlists and tracks, with fields matching
  the workflow's `name`, `uri`, `description`, `added_at`, and `playlistName`
  mappings.
- Import `workflow.json`; replace the sample NocoDB project and table IDs and
  confirm the table fields and filters match your NocoDB instance.

## Usage

Test manually with a Spotify account and NocoDB test tables. Review the
workflow's Schedule Trigger before activation: it is configured with a
minute-based interval, so change it to the cadence you want for monthly
playlist maintenance.

## Example use cases

- Keep a monthly playlist synchronized with tracks recently added to a user's
  Spotify library.
- Maintain a NocoDB record of tracks already processed.

## Additional notes

This workflow can create Spotify playlists, change playlist contents, and
write to NocoDB. Test with a non-production account first. The workflow stores
Spotify track URIs and dates in NocoDB; review your data retention needs.
