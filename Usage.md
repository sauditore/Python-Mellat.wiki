# Important Notes : <br>
1- The bank does not accept your requests out of registered IP addresses. <br>
2- Redirect Address MUST be your domain or an other address that resolves registered IP Address <br>
3- You have about 15 minutes to verify incoming payment before auto transaction reversal <br>

## Sample Code : <br>
#### Request Payment Token:
`from PyMellat.PyMellat import BMLPaymentAPI`<br>
`bml = BMLPaymentAPI('username', 'password', long(TerminalID))`<br>
`pay_token = bml.request_pay_ref(saved_random_number, price, call_back_address, extra_data)` <br>

#### Verify Payment : 
When payment is done by user, user returns to call_back_address with POST method.<br>
POST parameters : RefId, ResCode, SaleOrderId, SaleReferenceId <br>

`bml = BMLPaymentAPI(bank_username, bank_password, terminal_id)` <br>
`verify_res = bml.verify_payment(long(SaleOrderId), long(SaleReferenceId))` <br>

#### Settle Request: <br>
If every thing was OK and verify_res[0] == '0' : <br>
`bml.settle_payment(long(SaleOrderId), SaleReferenceId)` <br>
<br>

You made it ;)