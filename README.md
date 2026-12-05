# Silverstripe Cleaner Tinymce Config module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-cleaner_tinymce_config.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-cleaner_tinymce_config)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-cleaner_tinymce_config/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-cleaner_tinymce_config/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-cleaner_tinymce_config/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-cleaner_tinymce_config?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/cleaner_tinymce_config/version)](https://packagist.org/packages/sunnysideup/cleaner_tinymce_config)
[![License](https://poser.pugx.org/sunnysideup/cleaner_tinymce_config/license)](https://packagist.org/packages/sunnysideup/cleaner_tinymce_config)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/cleaner_tinymce_config/d/monthly)](https://packagist.org/packages/sunnysideup/cleaner_tinymce_config)


## TL;DR

There are three ways to use this module:

### 1. set main editor

```yml
Sunnysideup\CleanerTinyMCEConfig\Config\HTMLEditorConfigOptions:
  main_editor: basic
```

This will make all your TinyMCE editors in your project be `basic`.

### 2. set config for individual editors

If you need different editors for different fields, then you can use configs on a case by case basis.

```php

use SilverStripe\Forms\HTMLEditor\HTMLEditorField;


    function getCMSFields() {
        $fields = parent::getCMSFields();
        $fields->addFieldsToTab(
            'Root.Main',
            [
                HTMLEditorField::create('Content')
                    ->setEditorConfig('cms'),                
                HTMLEditorField::create('InlineContent')
                    ->setEditorConfig('inline'),                
                HTMLEditorField::create('ParagraphsContent')
                    ->setEditorConfig('paragraphs'),
                HTMLEditorField::create('HeadingsContent')
                    ->setEditorConfig('heading'),
                HTMLEditorField::create('BasicContent')
                    ->setEditorConfig('basic'),
                HTMLEditorField::create('BasicContentWithButon')
                    ->setEditorConfig('basicbutton')
            ]
        );
        return $fields;
    }

```

### 3. add your own recipe (and use as above)

What is super useful is that you can take one of the recipes above and then use 
`based_on` to just remove / add a few buttons / etc....

```yml
Sunnysideup\CleanerTinyMCEConfig\Config\HTMLEditorConfigOptions:
  editor_configs:
    customconfig:
      based_on: basic
      enabled_plugins:
        - A
        - B
        - C
            
      disabled_plugins:
        - A
        - B
        - C

      add_buttons:
        1:
          - A
          - B
          - C
        2:
          - A
          - B
          - C
        3:
          - A
          - B
          - C
      lines:
        1:
          - A
          - B
          - C
        2:
          - A
          - B
          - C
        3:
          - A
          - B
          - C
      remove_buttons:
        - A
        - B
        - C
      add_macrons: true
      options:
        skin: 'silverstripe'
        width: 80ch
      blocks:
        p: 'paragraph'
        
```

You may also consider using the `onBeforeWrite` method on DataObjects to clear more tags for, for example, inline content.


Also consider:

```yml

---
Name: tiny_mce_editor_uset
---

#first reset the array
SilverStripe\Forms\HTMLEditor\TinyMCEConfig:
  editor_css: null
---
Name: tiny_mce_editor_set
---
#then set our desired files
SilverStripe\Forms\HTMLEditor\TinyMCEConfig:
  editor_css:
    - 'themes/base/dist/editor.css'
    - 'https://fonts.googleapis.com/css?family=Roboto:100,300,400,500,700'
```


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/cleaner_tinymce_config
```

### Configuration



In the `_config` folder you will find the `cleaner_tinymce_config.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `cleaner_tinymce_config.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
