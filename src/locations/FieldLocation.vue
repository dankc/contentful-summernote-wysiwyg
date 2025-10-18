<template>
  <section class="wysiwyg">
    <div class="wysiwyg__button-container">
      <button class="wysiwyg__button" @click="selectAsset">Select Asset</button>
    </div>
    <div ref="summernoteRef"></div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

const { sdk } = defineProps(
  { sdk: Object }
);

const summernoteRef = ref();

const selectAsset = async function () {
  const asset = await sdk.dialogs.selectSingleAsset();
  if( asset ) $(summernoteRef.value).summernote('insertImage', asset?.fields.file[locale].url);
}


$(() => {
  $(summernoteRef.value).summernote({
    language: 'en-US',
    height: 300,
    fontSizeUnits: ['px', 'rem'],
    lineHeights: ['1', '1.25', '1.5', '2'],
    toolbar: [
      ['style', ['bold', 'italic', 'underline', 'clear']],
      ['font', ['strikethrough']],
      ['fontsize', ['fontsize', 'fontsizeunit']],
      ['insert',['link', 'picture', 'video', 'table']],
      ['color', ['color']],
      ['para', ['ul', 'paragraph', 'style']],
      ['height', ['height']],
      ['code',['codeview']],
      ['fullscreen', ['fullscreen']],
    ],
    callbacks: {
      onChange: (e) => {
        sdk.field.setValue(e);
      },
      onBlur: () => {
        const code = $(summernoteRef.value).summernote('code');
        sdk.field.setValue(code);
      }
    }
  });

  // Set existing content
  $(summernoteRef.value).summernote('code', sdk.field.getValue());

  // Resize field window
  sdk.window.startAutoResizer();
});
</script>

<style>
.wysiwyg__button-container {
  display: flex;
  justify-content: flex-end;
  padding-bottom: 16px;
}
/* Using Contentful's styles to make it appear native */
.wysiwyg__button {
  display: block;
  max-width: 240px;
  min-height: 2rem;
  padding: 0.25rem 0.75rem;
  border: 1px solid rgb(207, 217, 224);
  border-radius: 6px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  color: rgb(17, 27, 43);
  font-family: "Geist Sans", -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol";
  font-size: 0.875rem;
  font-weight: 500;
  line-height: 1.25;
}
</style>