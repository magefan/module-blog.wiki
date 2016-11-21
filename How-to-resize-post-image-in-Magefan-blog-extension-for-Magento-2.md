### To get resized post image you can use next code in your template files:

`
<?php
   $width = 100;

   $height = 150;
?>


<img src="<?php echo $this->helper('Magefan\Blog\Helper\Image')->init($_post->getFeaturedImg())->resize($width, $height); ?>"  alt="<?php echo $block->escapeHtml($_post->getTitle(), null, true) ?>" />
`

If you are missing Image helper you can get it from **git repo**.