# Required/Optional Fields - Main concept

There is a concept: 
* if the input model field is, for example, String (and not Option<String>) - the field is required.
* if the input model field is Option<String> - the field is optional;
* if there is an Default Value in the field description - the field became optional in any cases;


```rust
#[derive(MyHttpInput)]
pub struct DefaultStringQueryInputModel {
    #[http_query(name : "noDefault", description=: "Test")]
    pub no_default: String, //Required Field

    #[http_query(name = "withDefault"; description: "MyDescription", default: "MyDefault")]
    pub with_default: String, //Optional Field

    #[http_query(name : "noDefaultOpt", description=: "Test")]
    pub no_default_opt: Option<String>, //Optional Field

    #[http_query(name = "withDefaultOpt"; description: "MyDescription", default: "MyDefault")]
    pub with_default_opt: Option<String>, //Optional Field
}
```


# Default values


A default value can be specified inside the field description as a Value for types such as:
* i8...i64;
* u8...u64;
* f32, f64
* String,
* DateTimeAsMicroseconds

Example
```rust
#[derive(MyHttpInput)]
pub struct DefaultStringQueryInputModel {
    #[http_query(name = "withDefault"; description: "MyDescription", default: "MyDefault")]
    pub with_default: String, 
}
```