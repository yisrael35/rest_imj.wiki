<p align="center">
  <h1 align="center">Balance service</h1>
  <p align="center">
    Documentation to Balance service
  <hr>
  </p>
</p>


The Balance Service is always listening to a "queue" in RabbitMQ (see configcuration).
The service get messages from queue called "{env}.main.balance" and return response to queue "{env}.balance.main"
 
Flow: listening -> recive MSG -> process MSG -> in update also lock balance db table -> make actions and calcualtion on balance table -> return to main response



## Update balance by Transaction
Request Parameters:
<table style="text-align:center">
  <tr>
    <th>Field</th>
    <th>type</th>
    <th>Required</th>
    <th>Options/Description</th>
  </tr>
  <tr>
    <td>id</td>
    <td>string</td>
    <td>yes</td>
    <td>any vaild uuid</td>
  </tr>
  <tr>
    <td>type</td>
    <td>string</td>
    <td>yes</td>
    <td>update_balance_by_transaction</td>
  </tr>
  <tr>
    <td>data</td>
    <td>object</td>
    <td>yes</td>
    <td></td>
  </tr>
  <tr>
    <td>data.supplier_id / data.client_id</td>
    <td>number</td>
    <td>yes</td>
    <td>existing value</td>
  </tr>
  <tr>
    <td>data.currnecy_id</td>
    <td>number</td>
    <td>yes</td>
    <td>existing value</td>
  </tr>
  <tr>
    <td>data.direction</td>
    <td>string</td>
    <td>yes</td>
    <td>from_owner / to_owner</td>
  </tr>
  <tr>
    <td>data.transaction_id</td>
    <td>number</td>
    <td>yes</td>
    <td>existing value </td>
  </tr>
  <tr>
    <td>data.amount</td>
    <td>number</td>
    <td>yes</td>
    <td></td>
  </tr>
</table>

```js
{
      id: '33e3e194-1bd8-11ed-ae87-9c7bef452fa0',
      type: 'update_balance_by_transaction',
      data: {
        currnecy_id: 1,
  			transaction_id: 9,
  			client_id: 19,
        amount: 20,
        direction: 'from_owner',      
     }
}
```

## get balance 

Request Parameters:
<table style="text-align:center">
  <tr>
    <th>Field</th>
    <th>type</th>
    <th>Required</th>
    <th>Options/Description</th>
  </tr>
  <tr>
    <td>id</td>
    <td>string</td>
    <td>yes</td>
    <td>any vaild uuid</td>
  </tr>
  <tr>
    <td>type</td>
    <td>string</td>
    <td>yes</td>
    <td>get_balance</td>
  </tr>
  <tr>
    <td>data</td>
    <td>object</td>
    <td>yes</td>
    <td></td>
  </tr>
  <tr>
    <td>data.client_id / data.supplier_id</td>
    <td>number</td>
    <td>no</td>
    <td>existing value</td>
  </tr>
  <tr>
    <td>data.currency_id</td>
    <td>number</td>
    <td>no</td>
    <td>existing value</td>
  </tr>
  <tr>
    <td>data.type</td>
    <td>string</td>
    <td>yes</td>
    <td>owner / client / supplier</td>
  </tr>
</table>

```js
{
  id: '33e3e194-1bd8-11ed-ae87-9c7bef452fa0',
  type: 'get_balance',
  data: {
    type: 'owner',
    currency_id: 4,
  },
}
```

