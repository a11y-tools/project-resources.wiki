## Present
* Darien Large
* Jemma Ku
* Alka Mishra
* Jon Gunderson

## Notes
* No known issues with current A11yFirst plugins, problems reported from users are non-A11yFirst issues, some users want more training on accessibility features of editor
* Media Library Module of Drupal 8
  * They enable bluk uploads, so custom scripting not part of Drupal modules
  * Drupal 8 does not have a very well defined APIs for managing images
  * Using Indentity API of Drupal 8, you can add tags, versions, folders...
     * Similar for other popular image management things
     * The down side is the dialog 

## Current Ways to Add Images
* Slide Field (Part of editing page)
* File browser (maybe based on CKEditor file browser): Used to upload any images and other types of files to the server (using Entity API)
  * Browse to the file or image and select the file and it is inserted as an entity
  * There are some Drupal 8 modules and Javascript libraries to configure using CKEditor file browser
  * Brings up a dialog to identify the types of file and if an image can add ALT text content

## Resources identified by Darien used for File Browser Installation and Configuration

*File Browser requires the imagesLoaded library. [Download the newest release of imagesLoaded(https://github.com/desandro/imagesloaded releases and place it in /libraries)
* File Browser requires the Masonry library. [Download the newest release of Masonry library](https://github.com/desandro/masonry/releases and place it in /libraries)
* [media_bulk_upload](https://ftp.drupal.org/files/projects/media_bulk_upload-8.x-1.0-alpha24.tar.gz)
* [file_browser](https://ftp.drupal.org/files/projects/file_browser-8.x-1.1.tar.gz)
* [entity_embed](https://ftp.drupal.org/files/projects/entity_embed-8.x-1.0-beta3.tar.gz)
* [entity_browser](https://ftp.drupal.org/files/projects/entity_browser-8.x-2.1.tar.gz)
* [embed](https://ftp.drupal.org/files/projects/embed-8.x-1.0.tar.gz)
* [dropzonejs](https://ftp.drupal.org/files/projects/dropzonejs-8.x-2.0-alpha4.tar.gz)

### Sample Commands:
```git clone https://github.com/enyo/dropzone
git clone https://github.com/desandro/imagesloaded
git clone https://github.com/desandro/masonry/

wget https://ftp.drupal.org/files/projects/media_bulk_upload-8.x-1.0-alpha24.tar.gz https://ftp.drupal.org/files/projects/file_browser-8.x-1.1.tar.gz https://ftp.drupal.org/files/projects/entity_embed-8.x-1.0-beta3.tar.gz https://ftp.drupal.org/files/projects/entity_browser-8.x-2.1.tar.gz https://ftp.drupal.org/files/projects/embed-8.x-1.0.tar.gz https://ftp.drupal.org/files/projects/dropzonejs-8.x-2.0-alpha4.tar.gz

for a in `ls -1 *.tar.gz`; do tar -zxvf $a; done


drush -y pm-enable media_bulk_upload file_browser entity_embed entity_browser embed dropzonejs media_library
```

### Other Actions
* Add File Browser to text filter(s)
* Remove Image button from text filter(s) (?)


## Next Steps
* Alka will try to setup the "file browser" configuration on our development server
