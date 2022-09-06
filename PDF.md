### Create/ delete pdf and send it over an email

> The PDF file summarize bid proposal.
It can be sent automatically to the costumer email directly.
Supports Hebrew & English pdf generation according to language field in bid.


### Create a new PDF file
* You need to pass a token 

> **POST** http://localhost:3001/pdf


To create a new pdf, you'll need to send request with the following parameters:

> - **bid_id (string)**
> - **email (string)** optional fields that will send an email with attached pdf

 ```json
{
    "bid_id": "19346d9c-5505-11ec-97ff-c465169a33cf",
    "email": "test@gmail.com"
}
```

### Delete pdf by file name
* You need to pass a token 

> **DELETE** http://localhost:3001/pdf/:file_name


For that, you'll need to send request with file name

Example: 
 ```json
http://localhost:3001/pdf/he_pdf_1651571248891
```