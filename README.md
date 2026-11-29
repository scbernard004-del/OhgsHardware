# OHGS Hardware — complete website

This is the full v46-video-recovery website, ready for a new GitHub repository and a new Vercel project. All pages, product pictures, flyers, 22 MP4 video variants and 11 video posters are included. The latest inline OHGS logo, English/Kiswahili, saved theme and muted autoplay updates are preserved.

Read **START_HERE.txt** for the complete setup. For a fresh project, use the full **OHGS_GITHUB_UPLOAD_READY.zip**. Extract it before copying the files.

## Create a new repository

The easiest full upload on Windows is GitHub Desktop:

1. Choose **File > New repository**, name it `ohgs-hardware-2026`, then create it.
2. Choose **Repository > Show in Explorer**. Copy all extracted website files and folders into that repository folder. `index.html`, `package.json`, `vercel.json` and `media` must be directly inside it.
3. Return to GitHub Desktop. Enter `Initial OHGS website with video fixes`, then **Commit to main**.
4. Choose **Publish repository**, confirm the repository details and publish it to your GitHub account.

There are more than 100 files, so GitHub Desktop is the simplest way to upload the whole website together. If using GitHub's website, upload at most 100 files per batch and preserve the exact folder paths. Read **UPLOAD_TO_GITHUB.txt**.

## Create a new Vercel project

Choose **Add New > Project**, import the new repository and use these settings:

| Setting | Value |
| --- | --- |
| Project name | `ohgs-hardware-2026`, or another available lowercase name |
| Framework Preset | Other |
| Root Directory | `./` |
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Install Command | Automatic/default |

Deploy and wait for **Ready**. Open the `.vercel.app` address Vercel assigns. Website pages, photos, videos and WhatsApp enquiries work without email settings. Optional contact-email delivery requires your own SMTP settings in Vercel; these are not copied from another project.

## Verify the new address

1. Open `/version-check.txt`: expect `v46-video-recovery`.
2. Open `/deploy-test`, press **Check deployed files**: expect **33 / 33** videos and posters and **10 / 10** new flyer files available.
3. Open Home and Gallery. Visible videos start muted when browser/device preferences permit; **Sound on** enables audio.
4. Test English/Kiswahili, light/dark mode, navigation and WhatsApp links.

The build rejects missing video files with their exact paths. Keep the full `media` folder. There is no old Git history or Vercel project link in this package.

After the new address works, you can move the existing custom domain using **DEPLOY_TO_NEW_VERCEL.txt**. Creating a new project does not move the domain automatically.

## Local commands

```sh
npm ci
npm run qa
npm run build
npm run dev
```

Official setup references: [GitHub Desktop](https://docs.github.com/en/desktop/overview/creating-your-first-repository-using-github-desktop), [Vercel Git deployments](https://vercel.com/docs/git), [Vercel build settings](https://vercel.com/docs/builds/configure-a-build).
