# APIs
A page containing additional information related to any APIs used in this project.
## Collins Dictionary
### Entries
The Collins Dictionary API sends HTML content as a long string. The entry content usually consists of the following:

#### Tags
The only tags used (so far) are `h1`,`div`, and `span`. The `h1` tag is used for the entry word requested.

#### Class attributes
_Note: for explanations, assume that we are using an English --> French dictionary._
* `hom`: Main, unnumbered section. Indicates a different "type" of use for a particular word. 
```
Examples: noun, transitive verb, intransitive verb
```
* `cit`: Generally, a phrase containing the **English** entry without any examples.
```
Example (entry = 'board'): "on the board"
```
* `cit lang_{fr or en-gb}`
* `gramGrp`
* `lbl`
* `re`
* `sense`: Refers to the "translation" or meaning of an entry _or_ `cit`.
```
Example (entry = 'board'): "on the board" [.re] --> "au tableau" [.sense]
```

#### Tag + attribute patterns
##### `cit`
* Usually found inside `re`s.
***
