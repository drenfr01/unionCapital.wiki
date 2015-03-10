Note: for content you're going to interact with on a laptop, consider col-xs-12 col-md-12 in the divs.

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

For a panel to act as a link, you need to add the `panel-link` class to the element. Be sure to include an ID to reference in Meteor.events(). Basically just adds a hand over the region on laptop to indicate you can click on it. Also, need to register helper to actually handle click event (register it on the id below)


This also works:    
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