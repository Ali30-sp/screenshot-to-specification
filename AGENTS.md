<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

- Keep the existing Scartigo services unchanged; HR demo state lives in a separate client-side context so presentation work cannot change store data or authentication.
- HR section views share the `/admin/hr/$section` route and reusable table controls; store routes remain independently accessible.
- Keep grocery presentation data in `src/lib/mart` and serve its tools through `/admin/store/$section`; do not couple it to the original Scartigo store services, so demos cannot overwrite established store records.
