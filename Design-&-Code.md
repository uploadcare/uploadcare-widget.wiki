# Widget design & code key concepts

## uploadcare-widget

### States of widget

#### Ready

<img src="https://ucarecdn.com/bc30b9b5-bd42-4c1d-944b-0f153e4a1c0e/1.PNG" alt="" height="40"/>

```html
<div class="uploadcare-widget -status-ready" data-status="ready">
    <div class="uploadcare-widget-dragndrop-area">
        drag &amp; drop any files
    </div>
    <div class="uploadcare-widget-status uploadcare-widget-circle uploadcare-widget-circle--canvas">
        <canvas width="624" height="624"></canvas>
    </div>
    <div class="uploadcare-widget-text"></div>
    <div tabindex="0" role="button" class="uploadcare-widget-button uploadcare-widget-button-open">Choose a file</div>
    <div tabindex="0" role="button" class="uploadcare-widget-button uploadcare-widget-button-cancel">Cancel</div>
    <div tabindex="0" role="button" class="uploadcare-widget-button uploadcare-widget-button-remove">Remove</div>
</div>
```

#### Started (browser support canvas)

<img src="https://ucarecdn.com/0b67d5b9-0a2a-450b-baaf-fa3779458bcd/3.PNG" alt="" height="40"/>

```html
<div class="uploadcare-widget uploadcare-widget-status-started" data-status="started">
    <div class="uploadcare-widget-dragndrop-area">
        Drop a file here
    </div>
    <div class="uploadcare-widget-status uploadcare-widget-circle uploadcare-widget-circle--canvas">
        <canvas width="66" height="66"></canvas>
    </div>
    <div class="uploadcare-widget-text">Uploading... Please wait.</div>
    <div tabindex="0" role="button" class="uploadcare-widget-button uploadcare-widget-button-open">Choose images</div>
    <div tabindex="0" role="button" class="uploadcare-widget-button uploadcare-widget-button-cancel">Cancel</div>
    <div tabindex="0" role="button" class="uploadcare-widget-button uploadcare-widget-button-remove">Remove</div>
</div>
```

#### Loaded

<img src="https://ucarecdn.com/ae104293-f2b8-4894-ab1a-fc4ef15f61b4/2.PNG" alt="" height="40"/>

```html
<div class="uploadcare-widget uploadcare-widget-status-loaded" data-status="loaded">
    <div class="uploadcare-widget-dragndrop-area">
        Drop a file here
    </div>
    <div class="uploadcare-widget-status uploadcare-widget-circle uploadcare-widget-circle--canvas">
        <canvas width="64" height="64"></canvas>
    </div>
    <div class="uploadcare-widget-text">
        <div class="uploadcare-widget-file-name uploadcare-link" tabindex="0" role="link">1 file</div><!--
-->
        <div class="uploadcare-widget-file-size">,
            656&nbsp;KB
        </div>
    </div>
    <div tabindex="0" role="button" class="uploadcare-widget-button uploadcare-widget-button-open">Choose images</div>
    <div tabindex="0" role="button" class="uploadcare-widget-button uploadcare-widget-button-cancel">Cancel</div>
    <div tabindex="0" role="button" class="uploadcare-widget-button uploadcare-widget-button-remove">Remove</div>
</div>
```

#### Error

<img src="https://ucarecdn.com/dc7eee7d-2592-43ce-ac4e-4c07b59feadc/4.PNG" alt="" height="40"/>

```html
<div class="uploadcare-widget uploadcare-widget-status-error" data-status="error">
    <div class="uploadcare-widget-dragndrop-area">
        Drop a file here
    </div>
    <div class="uploadcare-widget-status uploadcare-widget-circle uploadcare-widget-circle--canvas">
        <canvas width="66" height="66"></canvas>
    </div>
    <div class="uploadcare-widget-text">Only images allowed</div>
    <div tabindex="0" role="button" class="uploadcare-widget-button uploadcare-widget-button-open">Choose images</div>
    <div tabindex="0" role="button" class="uploadcare-widget-button uploadcare-widget-button-cancel">Cancel</div>
    <div tabindex="0" role="button" class="uploadcare-widget-button uploadcare-widget-button-remove">Remove</div>
</div>
```