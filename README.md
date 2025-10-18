# Contentful Vue app

A WYSIWYG editor for Contentful using [Summernote](https://summernote.org/).

## Install
```bash
npm i --legacy-peer-deps
```

## Local
Run locally and test in Contentful to set up a WYSIWYG with your desired options.

```bash
npm run dev
```

## Build
When you're ready to install in your Contentful account:

```bash
npm run build
```
then upload the contents of the "dist" directory. Contentful will complain about pathing because of the scripts and CSS in the head of index.html; ignore it.