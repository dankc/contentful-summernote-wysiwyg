<template>
  <div id="summernote"></div>
</template>

<script setup lang="ts">
import type { FieldAppSDK } from '@contentful/app-sdk';

const { sdk } = defineProps<{ sdk: FieldAppSDK }>();

$(() => {

  $('#summernote').summernote({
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
        const code = $('#summernote').summernote('code');
        sdk.field.setValue(code);
      }
    }
  });

  // Set existing content
  $('#summernote').summernote('code', sdk.field.getValue());

  // Resize field window
  sdk.window.startAutoResizer();
});
</script>