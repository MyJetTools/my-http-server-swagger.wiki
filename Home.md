Welcome to the my-http-server-swagger wiki!


## Creating structure which is going to be an Http Action 

### Parameters that can be used

* method: "GET", "POST", "PUT", "DELETE" etc.
* route = route of request. 
* description - goes to swagger;
* controller - goes to swagger;
* input_data - optional - model with input request data;
* result - array of elements {status_code: 200, description: "Ok response", model: "CryptoDepositAddressesResponse"}
  * model - is optional


### Examples
With input data
```rust

#[my_http_server_swagger::http_route(
    method: "GET",
    route: "/api/generate",
    description: "Generate crypto deposit address",
    controller: "CryptoDeposit",
    input_data: "GetCryptoDepositAddressRequest",
    result:[
        {status_code: 200, description: "Ok response", model: "CryptoDepositAddressesResponse"},
    ]
)]
pub struct GetCryptoDepositAddressesAction {
    app: Arc<AppContext>,
}

impl GetCryptoDepositAddressesAction {
    pub fn new(app: Arc<AppContext>) -> Self {
        Self { app }
    }
}

async fn handle_request(
    action: &GetCryptoDepositAddressesAction,
    input_data: GetCryptoDepositAddressRequest,
    ctx: &HttpContext,
) -> Result<HttpOkResult, HttpFailResult> {
   todo!("Implement);
}

```

Without input data
```rust

#[my_http_server_swagger::http_route(
    method: "GET",
    route: "/api/generate",
    description: "Generate crypto deposit address",
    controller: "CryptoDeposit",

    result:[
        {status_code: 200, description: "Ok response", model: "CryptoDepositAddressesResponse"},
    ]
)]
pub struct GetCryptoDepositAddressesAction {
    app: Arc<AppContext>,
}

impl GetCryptoDepositAddressesAction {
    pub fn new(app: Arc<AppContext>) -> Self {
        Self { app }
    }
}

async fn handle_request(
    action: &GetCryptoDepositAddressesAction,
    ctx: &HttpContext,
) -> Result<HttpOkResult, HttpFailResult> {
   todo!("Implement);
}

```
