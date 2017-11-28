External data comes in from these sources:

  1. onScriptLoaded(subject data) - from pages/*.js
    * flash.js switches the page and then passes data to Program object

  1. onLoadData(data) - from an external windows such as Sanskrit Keyboard
    * postMessage: window.addEventListener("message", function(e) {
    * flash.js reads the data to generate a new page and then passes data to Program object

  1. from getCards data service
    * directly handled by Program object

  1. from localStorage
    * onstartup
    * when previous session is stored in localStorage

## Data Portal:
program.loadData(data)  
Card(quest) constructor  

The incoming data object is external to the closure compiler,
and therefore references to it must use brackets-quoted-string notation.
  1. We first pass the data object to program.loadData().
  1. Here the data is pulled out and loaded into internal objects, and the original external data object is discarded.
  1. The internal objects are then accessed by dot-notation.
