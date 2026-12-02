# Log To Console

**Custom Tag Template for Google Tag Manager**

Log one or multiple values to console.  

[![Template Status](https://img.shields.io/badge/Community%20Template%20Gallery%20Status-published-green)](https://tagmanager.google.com/gallery/#/owners/mbaersch/templates/log-to-console-tag) ![Repo Size](https://img.shields.io/github/repo-size/mbaersch/log-to-console-tag) ![License](https://img.shields.io/github/license/mbaersch/log-to-console-tag)

This template serves as a way to use the browser's console in containers with no access to Custom HTML tags ([restricted tag types](https://developers.google.com/tag-platform/tag-manager/restrict)).  

## Usage 
Add at least one constant value or variable to the list and pick an output format. If more than one value is defined, you can either log every value seperately or create only one log entry with all values converted to string or an array.

## Log in debug mode only
If enabled, the tag does not log anything if executed.

## Text and background colors
 Only when *string* is used as log format, the output can be styled using CSS color values for text and background.
