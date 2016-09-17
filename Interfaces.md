## `text_nominal` type

```html
<div class="description-container">
    <h1>Paragraph Classification</h1>
    <p>
        Choose whether the text below contains a real person name or not.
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

## WIP: `ner_complete` type

```html
<div class="row description-container">
  <h1 class="col-xs-12 col-sm-8">Named Enity Recognition</h1>
  <div class="col-xs-12 col-sm-4 button-container">
    <button class="btn btn-secondary annotation-button" onclick="window.ner_complete.skip()">
      Skip this document
    </button>
  </div>
</div>

<div class="paragraph-container">
  {{#content}}
    <div class="row">
      <div class="col-xs-12 col-sm-2 hidden-xs-down paragraph-marker">
        paragraph:
      </div>
      <div class="col-xs-12 col-sm-8 paragraph">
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
    </div>
  {{/content}}
</div>

<div class="col-xs-12 col-sm-4 offset-sm-8 button-container">
  <button class="btn btn-secondary annotation-button" onclick="window.ner_complete.saveAnnotation()">
    Save annotation
  </button>
</div>
```

```scss
.button-container {
  text-align: right;
}

.paragraph-container {
  margin-top: 2rem;

  .paragraph-marker {
    color: #EFEFEF;
    font-style: italic;
  }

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

  _this = undefined

  # uncomment to overwrite interface registration at AnnotationLifecylce
  constructor: ->
    _this = this
    this.payload = undefined
    this.tokens = []

    # iterate over all tokens and save them in an array
    this.initTokens()

    $('.token').click ->
      console.log 'token was clicked!'

    super

  initTokens: ->
    this.iterationMemory = { count: 0, kind: '' }
    $('.token').each (index, element) ->
      $token = $(element)
      tokenKind = 'COM' if $token.hasClass('COM')
      tokenKind = 'PER' if $token.hasClass('PER')

      if _this.iterationMemory.count > 0
        $token.addClass(_this.iterationMemory.kind)
        _this.addTokenToList($token, _this.iterationMemory.kind)
        _this.iterationMemory.count = _this.iterationMemory.count - 1

      else if tokenKind
        _this.addTokenToList($token, tokenKind)
        tokenLength = $token.data('token-length')
        if tokenLength > 1
          _this.iterationMemory = { count: (tokenLength - 1), kind: tokenKind }

    console.log this.tokens

  addTokenToList: ($token, tokenKind) ->
    tokenIndex = this.tokens.length
    $token.data('token-id', tokenIndex)
    this.tokens[tokenIndex] = {
      $token: $token
    }

  iterate: (template, data) ->
    this.payload = data
    super.iterate(template, data)

  saveAnnotation: ->
      this.saveChanges(this.payload)

window.ner_complete = new ner_complete()
```