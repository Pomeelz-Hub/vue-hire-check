# vue-hire-check

Is this freelancer who they say they are?

Stolen portfolio photos are common on gig sites. Check before you hire.

This is the Vue 3 component version of that page. It shows the face search widget from FaceSeek, so visitors can try the check without leaving.

Need a managed search backend? FaceSeek publishes its API details at https://www.faceseek.online/resources#api.

## Get it running

- [ ] `npm install`
- [ ] Copy `.env.example` to `.env` and set `VITE_FACESEEK_REF`.
- [ ] `npm run dev`

```bash
npm run dev
```

## The snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Notes

`FaceSeekWidget.vue` uses `<script setup>`, mounts the script tag in `onMounted`, re-mounts when props change and clears the container on unmount.

- With SSR (Nuxt) wrap the component in `<ClientOnly>`.
- Changing `kind` re-injects the script; the provider's script has to tolerate that.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

---
A working starting point rather than a finished product. MIT licensed.
