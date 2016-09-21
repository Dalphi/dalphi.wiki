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
  <h1 class="col-xs-12 col-sm-8">Named Entity Recognition</h1>
  <div class="col-xs-12 col-sm-4 button-container">
    <button class="btn btn-secondary annotation-button" onclick="window.ner_complete.skip()">
      Skip this document
    </button>
  </div>
</div>
<div class="row description-container">
  <div class="col-xs-12 col-sm-2 marker">
    color symbology:
  </div>
  <div class="col-xs-12 col-sm-10 color-symbology">
    <span class="token PER">PER</span>
    <span class="token COM">COM</span>
  </div>
</div>

<div class="paragraph-container">
  {{#content}}
    <div class="row">
      <div class="col-xs-12 col-sm-2 hidden-xs-down marker">
        paragraph:
      </div>
      <div class="col-xs-12 col-sm-8 paragraph">
        {{#.}}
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

.marker {
  color: #C2C2C2;
  font-style: italic;
  text-align: right;
}

.description-container {
  margin-top: 1rem;

  .color-symbology {
    padding: 0;

    span {
      color: white;
      padding: 2px 10px;
    }
  }
}

.paragraph-container {
  margin-top: 2rem;
  padding-top: 1rem;

  .paragraph {
    background-color: #EFEFEF;
    margin-bottom: 2rem;
    padding: 0.4rem 0.7rem 0.5rem;
  }
}

.token {
  cursor: pointer;
  padding: 0 0 0 2px;

  &:not(.COM):not(.PER):hover {
    background-color: #ffffff;
    box-shadow: 0 0 10px 5px #ffffff;
  }

  &.PER {
    background-color: #93B449;

    &.selected {
      background-color: #BEE85E;
    }
  }

  &.COM {
    background-color: #7A88A5;

    &.selected {
      background-color: #A4B7DE;
    }
  }

  &.selected {
    border-top: 1px solid #f03232;
    border-bottom: 1px solid #f03232;

    &.left-end {
      border-left: 1px solid #f03232;
    }

    &.right-end {
      border-right: 1px solid #f03232;
    }
  }

  &.left-end {
    border-top-left-radius: 5px;
    border-bottom-left-radius: 5px;
    padding-left: 4px;
  }

  &.right-end {
    border-top-right-radius: 5px;
    border-bottom-right-radius: 5px;
    padding-right: 2px;
  }
}
```

```coffee
class ner_complete extends AnnotationIteration

  _this = undefined

  # uncomment to overwrite interface registration at AnnotationLifecylce
  constructor: ->
    _this = this
    this.$tokens = $('.paragraph-container .token')
    this.tokens = []
    this.selectedTokenIndex = -1
    this.knownKeys = [8, 9, 16, 37, 39, 49, 50]
    this.keyMap = []

    # iterate over all tokens and save them in an array
    this.initTokens()
    console.log this.tokens

    $(document).keydown (e) ->
      returnStatement = true
      returnStatement = false if _this.knownKeys.indexOf(e.keyCode) >= 0

      return returnStatement unless _this.keyMap.indexOf(e.keyCode) == -1
      _this.keyMap.push(e.keyCode)
      _this.actionFromKeyEvent()
      return returnStatement

    $(document).keyup (e) ->
      keyMapIndex = _this.keyMap.indexOf(e.keyCode)
      _this.keyMap.splice(keyMapIndex)

    this.$tokens.click ->
      $clickedToken = $(this)
      tokenIndex = $clickedToken.data('token-id')

      # handle the selection of a known token
      if tokenIndex >= 0
        _this.selectChunkWithTokenIndex(tokenIndex)
      else
        jQueryIndex = $clickedToken.index('.paragraph-container .token')
        _this.addNewToken($clickedToken, jQueryIndex)

    super

  initTokens: ->
    this.iterationMemory = { count: 0, kind: '', leftSiblingIndex: -1 }
    this.$tokens.each (index, element) ->
      $token = $(element)
      kind = 'COM' if $token.hasClass('COM')
      kind = 'PER' if $token.hasClass('PER')

      # this is a subsequent annotation
      if _this.iterationMemory.count > 0
        kind = _this.iterationMemory.kind
        leftSiblingIndex = _this.iterationMemory.leftSiblingIndex
        _this.addTokenToList($token, kind, index, leftSiblingIndex)
        _this.iterationMemory.count = _this.iterationMemory.count - 1
        _this.iterationMemory.leftSiblingIndex = index
        $token.addClass('right-end') if _this.iterationMemory.count == 0

      # this is a newly detected annotation
      else if kind
        _this.addTokenToList($token, kind, index, -1)
        tokenLength = $token.data('token-length')
        $token.addClass('left-end')
        $token.addClass('right-end') if tokenLength == 1
        if tokenLength > 1
          _this.iterationMemory = {
            count: (tokenLength - 1),
            kind: kind,
            leftSiblingIndex: index
          }

  actionFromKeyEvent: ->
    return if this.selectedTokenIndex < 0

    keyIsPressed = (keyId) ->
      _this.keyMap.indexOf(keyId) >= 0

    # backspace
    if keyIsPressed(8)
      _this.removeCurrentChunk()

    # shift
    if keyIsPressed(16)
      _this.removeTokenFromChunk('left') if keyIsPressed(37) # key '->'
      _this.removeTokenFromChunk('right') if keyIsPressed(39) # key '->'
      _this.selectNextChunk('left') if keyIsPressed(9) # key 'tab'

    else
      _this.changeTokenKind('PER') if keyIsPressed(49) # key '1'
      _this.changeTokenKind('COM') if keyIsPressed(50) # key '2'
      _this.addTokenToChunk('left') if keyIsPressed(37) # key '<-'
      _this.addTokenToChunk('right') if keyIsPressed(39) # key '->'
      _this.selectNextChunk('right') if keyIsPressed(9) # key 'tab'

  addTokenToChunk: (side) ->
    mostOuterTokenListIndex = this.getMostOuterTokenIndexFromChunk(this.selectedTokenIndex, side)
    mostOuterToken = this.tokens[mostOuterTokenListIndex]
    kind = mostOuterToken.kind
    targetIndex = if side == 'left' then mostOuterTokenListIndex - 1 else mostOuterTokenListIndex + 1
    return if targetIndex < 0 || targetIndex >= this.$tokens.length

    mostOuterToken.$token.removeClass("#{side}-end")
    $token = $(this.$tokens.get(targetIndex))
    $token.addClass("selected #{side}-end")

    if side == 'left'
      _this.addTokenToList($token, kind, targetIndex, -1)
      mostOuterToken.leftSiblingIndex = targetIndex
      this.tokens[targetIndex].rightSiblingIndex = mostOuterTokenListIndex

    else if side == 'right'
      _this.addTokenToList($token, kind, targetIndex, mostOuterTokenListIndex)
      mostOuterToken.rightSiblingIndex = targetIndex
      this.tokens[targetIndex].leftSiblingIndex = mostOuterTokenListIndex

  addNewToken: ($token, index) ->
    _this.addTokenToList($token, 'PER', index, -1)
    $token.addClass('left-end')
    $token.addClass('right-end')
    this.changeTokenState(this.selectedTokenIndex, false)
    this.selectedTokenIndex = index
    this.changeTokenState(this.selectedTokenIndex, true)

  removeTokenFromChunk: (side) ->
    mostOuterTokenListIndex = this.getMostOuterTokenIndexFromChunk(this.selectedTokenIndex, side)
    mostOuterToken = this.tokens[mostOuterTokenListIndex]
    return if mostOuterToken.leftSiblingIndex < 0 && mostOuterToken.rightSiblingIndex < 0

    if side == 'left'
      siblingIndex = mostOuterToken.rightSiblingIndex
      this.tokens[siblingIndex].leftSiblingIndex = -1
      mostOuterToken.rightSiblingIndex = -1

    else if side == 'right'
      siblingIndex = mostOuterToken.leftSiblingIndex
      this.tokens[siblingIndex].rightSiblingIndex = -1
      mostOuterToken.leftSiblingIndex = -1

    if siblingIndex >= 0
      mostOuterToken.$token.removeClass("#{side}-end")
      this.tokens[siblingIndex].$token.addClass("#{side}-end")

    mostOuterToken.$token.removeClass(mostOuterToken.kind)
    mostOuterToken.$token.removeClass('selected')
    this.selectedTokenIndex = siblingIndex if this.selectedTokenIndex == mostOuterTokenListIndex

  removeCurrentChunk: ->
    mostOuterTokenListIndex = this.getMostOuterTokenIndexFromChunk(this.selectedTokenIndex, 'left')
    modifier = (token, selected) ->
      token.$token.removeClass('PER COM left-end right-end selected')
      token.$token.data('token-id', -1)
      if token.leftSiblingIndex >= 0
        leftSibling = _this.tokens[token.leftSiblingIndex]
        leftSibling.rightSiblingIndex = -1
      token.leftSiblingIndex = -1
    this.tokenIterator(mostOuterTokenListIndex, modifier, false, false, true)

  selectNextChunk: (side) ->
    nextChunkId = this.findNextChunkIndex(this.selectedTokenIndex, side)
    this.selectChunkWithTokenIndex(nextChunkId)

  findNextChunkIndex: (startIndex, side) ->
    if this.tokens[startIndex]
      mostOuterTokenListIndex = this.getMostOuterTokenIndexFromChunk(startIndex, side)
      queryString = ":gt(#{mostOuterTokenListIndex}).left-end:first" if side == 'right'
      queryString = ":lt(#{mostOuterTokenListIndex}).right-end:last" if side == 'left'
      nextChunkId = $(".paragraph-container .token#{queryString}").data('token-id')

    unless nextChunkId
      queryString = '.paragraph-container .token.left-end:first' if side == 'right'
      queryString = '.paragraph-container .token.left-end:last' if side == 'left'
      nextChunkId = $(queryString).data('token-id')

    return nextChunkId

  selectChunkWithTokenIndex: (index) ->
    this.changeTokenState(this.selectedTokenIndex, false)
    this.changeTokenState(index, true)
    this.selectedTokenIndex = index

  getMostOuterTokenIndexFromChunk: (chunkMemberIndex, side) ->
    token = this.tokens[chunkMemberIndex]
    return chunkMemberIndex if side == 'left' && token.leftSiblingIndex == -1
    return chunkMemberIndex if side == 'right' && token.rightSiblingIndex == -1
    return this.getMostOuterTokenIndexFromChunk(token.leftSiblingIndex, side) if side == 'left'
    return this.getMostOuterTokenIndexFromChunk(token.rightSiblingIndex, side) if side == 'right'

  changeTokenState: (tokenIndex, selected) ->
    modifier = (token, selected) ->
      token.$token.addClass('selected') if selected
      token.$token.removeClass('selected') unless selected
    this.tokenIterator(tokenIndex, modifier, selected)

  changeTokenKind: (kind) ->
    return if this.selectedTokenIndex < 0

    console.log "change token kind to '#{kind}'"
    modifier = (token, kind) ->
      unless token.kind == kind
        token.kind = kind
        token.$token.removeClass('PER') if kind == 'COM'
        token.$token.removeClass('COM') if kind == 'PER'
        token.$token.addClass(kind)
    this.tokenIterator(this.selectedTokenIndex, modifier, kind)

  tokenIterator: (tokenIndex, modifier, args, leftDirection, rightDirection) ->
    return if tokenIndex < 0
    token = this.tokens[tokenIndex]
    modifier(token, args)

    # iterate recursively
    if !rightDirection && token.leftSiblingIndex >= 0
      this.tokenIterator(token.leftSiblingIndex, modifier, args, true, false)
    if !leftDirection && token.rightSiblingIndex >= 0
      this.tokenIterator(token.rightSiblingIndex, modifier, args, false, true)

  addTokenToList: ($token, tokenKind, index, leftSiblingIndex) ->
    $token.addClass(tokenKind)
    $token.data('token-id', index)
    this.tokens[index] = {
      $token: $token,
      index: index,
      kind: tokenKind,
      leftSiblingIndex: leftSiblingIndex,
      rightSiblingIndex: -1
    }

    if leftSiblingIndex >= 0
      leftSibling = this.tokens[leftSiblingIndex]
      leftSibling.rightSiblingIndex = index

  render: (template, data) ->
    window.annotationDocumentPayload = data
    super

  saveAnnotation: ->
    # collect all the annotations from the UI and save them as payload
      # firstToken = this.findNextChunkIndex(0, 'right')
    # while firstToken
    console.log 'TODO: the annotation will not be saved! (not implemented yet)'

    this.saveChanges(window.annotationDocumentPayload)

window.ner_complete = new ner_complete()
```