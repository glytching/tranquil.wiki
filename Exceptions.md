### Tranquil Exception

Tranquil's exception types all extend `RuntimeException` so, although they will provide some identity and traceability for exceptions which emerge from Tranquil, they do not force the calling code to handle checked exceptions.

##### `TranquilException`

General exceptions caught in Tranquil will be wrapped in this before being thrown back to the calling code.

##### `MappingException`

Any exceptions encountered when mapping between serialized and deserialized formats will be wrapped in this type.

##### `TranquilParserException`

Any exception encountered in the ANTLR listeners when parsing the projections/predicates  will be wrapped in this type. This exception will include the line and column number within the projection/predicate which caused the exception. 

### Examples

##### Invalid SQL

The invalid projection `a, ` will result in a `TranquilException` containing the message: `Failed to read incoming due to [Failed to parse expression due to: [ no viable alternative at input '<EOF>' ] at position: 2 in line 1]!`

The invalid projection `x+` will result in a `TranquilException` containing the message: `Failed to read incoming due to [Failed to parse expression due to: [ no viable alternative at input 'x+' ] at position: 2 in line 1]!`

##### Invalid JSON

Attempting to read this input: `not json` will result in a `MappingException` containing the message `Failed to deserialize [not json]!`.