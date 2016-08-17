## A more advanced interface example of the `text_nominal` type

```html
<div class="description-container">
    <h1>Paragraph Classification</h1>
    <p>
        Choose wether the text below contains a real person name or not.
    </p>
    
    {{#options}}
        <button class="btn btn-secondary annotation-button" onclick="window.text_nominal.annotateWith('{{.}}')">
            {{.}}
        </button>
    {{/options}}
    <button class="btn btn-secondary annotation-button" onclick="window.text_nominal.skip()">
        Skip this document
    </button>
</div>

<div class="row paragraph-container">
    <div class="col-xs-12 col-sm-8 offset-sm-2">
        <p>
            {{{content}}}
        </p>  
    </div>
</div>
```

```scss
.description-container {
    margin: 0 auto;
    text-align: center;
    width: 60%;
}

.paragraph-container {
    margin-top: 2.3rem;

    strong {
        color: #A70000;
        font-size: 1.2rem;
    }
}
```

```coffee
class text_nominal extends AnnotationIteration
    # uncomment to overwrite interface registration at AnnotationLifecylce
    constructor: ->
        $(document).keypress (e) ->
            $buttons = $('.annotation-interface:not(.template) .annotation-button')
            if e.which == 106
                console.log 'pressed J; emulate left button click'
                $buttons[0].click()
            else if e.which == 107
                console.log 'pressed K; emulate right button click'
                $buttons[1].click()
        super

    annotateWith: (label) ->
        @currentData.label = label
        this.saveChanges(@currentData)

window.text_nominal = new text_nominal()
```

## WIP: A more advanced interface example of the `ner_complete` type

```html
<div class="description-container">
    <h1>Named Enity Recognition</h1>
    <button class="btn btn-secondary annotation-button" onclick="window.ner_complete.skip()">
        Skip this document
    </button>
</div>

<div class="row paragraph-container">
    <div class="col-xs-12 col-sm-8 offset-sm-2">
      {{#content}}
        <div class="paragraph">
          {{#.}}
            <div class="sentence">
              {{#.}}
                {{#annotation}}
                  <span class="token {{annotation.label}}" data-token-length="{{annotation.length}}">
                    {{term}}
                  </span>
                {{/annotation}}
                {{^annotation}}
                  <span class="token">
                    {{term}}
                  </span>
                {{/annotation}}
              {{/.}}
            </div>
          {{/.}}
        </div>
      {{/content}}
    </div>
</div>

<button class="btn btn-secondary annotation-button" onclick="window.ner_complete.saveAnnotation()">
    Save annotation
</button>
```

```scss
.paragraph-container {
    .paragraph {
        background-color: #BBC2D1;
        margin-bottom: 4rem;
    }
}

.sentence {
    margin-bottom: 1rem;
}

.token {
    &.PER {
        background-color: red;
    }
    
    &.COM {
        background-color: green;
    }
}
```

```coffee
class ner_complete extends AnnotationIteration
    # uncomment to overwrite interface registration at AnnotationLifecylce
    constructor: ->
      this.payload = undefined
      super
    #     $(document).keypress (e) ->
    #         $buttons = $('.annotation-interface:not(.template) .annotation-button')
    #         if e.which == 106
    #             console.log 'pressed J; emulate left button click'
    #             $buttons[0].click()
    #         else if e.which == 107
    #             console.log 'pressed K; emulate right button click'
    #             $buttons[1].click()
    #     super

    # uncomment to overwrite standard mustache templating
    iterate: (template, data) ->
      this.payload = data
      super.iterate(template, data)

    saveAnnotation: ->
        this.saveChanges(this.payload)

window.ner_complete = new ner_complete()
```