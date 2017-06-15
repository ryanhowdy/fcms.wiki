# Frequently Asked Questions

## How do I change the Logo

The html to change the logo is located in ui/themes/default/templates/global/header.php.  Simply change line 20, by replacing 'ui/img/logo.gif' to point to your logo.

    <img src="<?php echo $TMPL['path']; ?>ui/img/logo.gif" alt="<?php echo $TMPL['sitename'];?>"/>