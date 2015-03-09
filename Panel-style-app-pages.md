Wrap every page with form or modular content in
```
<div class="col-xs-12 col-md-6 col-md-offset-3 text-center">
...
</div>
```

To create panels, wrap each element in 
```
<div class="col-xs-12 col-md-6 col-md-offset-3 page-panel">
...
</div>
```

For a panel to act as a link, you need to add a few elements. Wrap all content in the following elements:
```
<div class="row">
  <div class="col-xs-12">
    <a href="#">
      <div class="col-xs-12 col-md-6 col-md-offset-3 page-panel" id=????>
        ...
      </div>
    </a>
  </div>
</div>
```
Be sure to add an id to reference the panel.
