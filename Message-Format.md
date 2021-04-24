## Messages without variables
Normal messages are representated by ordinary strings:
`Hello World!`

## Messages with variables
Variables are represented through `{{ handlebars }}`.

Brackets that should not be parsed are prefixed with a `\`: `\{{ example }}`.

Examples:
- en_US: `{{ killer }} was killed by {{ victim }}!`<br />
  de_DE: `{{ victim }} wurde von {{ killer }} getötet!`
- en_US: `{{ seconds }} seconds left.`<br />
  de_DE: `{{ seconds }} Sekunden übrig.`