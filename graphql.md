# GraphQL Docs

_Here are some examples of how to integrate with the GraphQL server. Add the correct tokens before making those requests_

## MUTATIONS

### mutation SignIn

_headers_

```
Content-Type: application/json
X-CSRF-Token: 6qxhPNFVm4n08BfIqemoAhN4_rA7FS-ED5PgAbQiqGvODkKP7CKL1z66XrJ3k-dJBgGNzABdU-hFBaD4bgmjZA
```

_body_

```
mutation {
  signInUser(input: { email: "test123@test.com", password: "test123" }){
    token,
    user{
      email
    }
  }
}
```

### mutation CreateUser

_headers_

```
Content-Type: application/json
X-CSRF-Token: 6qxhPNFVm4n08BfIqemoAhN4_rA7FS-ED5PgAbQiqGvODkKP7CKL1z66XrJ3k-dJBgGNzABdU-hFBaD4bgmjZA
```

_body_

```
mutation {
  createUser(input: {email: "test123@test.com", password: "test123"}) {
    user {
      id
    }
  }
}
```

### mutation CreateProduct

_headers_

```
Content-Type: application/json
X-CSRF-Token: 6qxhPNFVm4n08BfIqemoAhN4_rA7FS-ED5PgAbQiqGvODkKP7CKL1z66XrJ3k-dJBgGNzABdU-hFBaD4bgmjZA
Bearer Token: eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo1LCJleHAiOjE2NzYwNzk2OTJ9.3fKl0k5vdx839m7qqNK81QB2Q_vV2puup9y3UxbfUW0
```

_body_

```
mutation CreateProduct {
  createProduct(
    input: {
      priceInDiamonds: 10
      name: "torta"
      shortDescription: "pequeno",
      description: "300 ml",
      image:"http://myimage.jpg"
    }
  ) {
    createdAt
    name
    priceInDiamonds
    userId
  }
}
```

### mutation DeleteProduct

_headers_

```
Content-Type: application/json
X-CSRF-Token: 6qxhPNFVm4n08BfIqemoAhN4_rA7FS-ED5PgAbQiqGvODkKP7CKL1z66XrJ3k-dJBgGNzABdU-hFBaD4bgmjZA
Bearer Token: eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo1LCJleHAiOjE2NzYwNzk2OTJ9.3fKl0k5vdx839m7qqNK81QB2Q_vV2puup9y3UxbfUW0
```

_body_

```
mutation DeleteProduct {
  deleteProduct(input:{
    id: 11,
  }){
    name
  }
}
```

### mutation UpdateProduct

_headers_

```
Content-Type: application/json
X-CSRF-Token: 6qxhPNFVm4n08BfIqemoAhN4_rA7FS-ED5PgAbQiqGvODkKP7CKL1z66XrJ3k-dJBgGNzABdU-hFBaD4bgmjZA
Bearer Token: eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo1LCJleHAiOjE2NzYwNzk2OTJ9.3fKl0k5vdx839m7qqNK81QB2Q_vV2puup9y3UxbfUW0
```

_body_

```
mutation {
  updateProduct(input:{
    name: "Café com leite",
    id:13,
  }) {
    name,
    id
  }
}
```

---

## QUERIES

### query allProducts

_headers_

```
Content-Type: application/json
X-CSRF-Token: 6qxhPNFVm4n08BfIqemoAhN4_rA7FS-ED5PgAbQiqGvODkKP7CKL1z66XrJ3k-dJBgGNzABdU-hFBaD4bgmjZA
Bearer Token: eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo1LCJleHAiOjE2NzYwNzk2OTJ9.3fKl0k5vdx839m7qqNK81QB2Q_vV2puup9y3UxbfUW0
```

_body_

```
{
  allProducts{
    id,
    name,
    userId,
    priceInDiamonds,
    shortDescription,
    description,
    createdAt
  }
}
```

### query allCustomers

_headers_

```
Content-Type: application/json
X-CSRF-Token: 6qxhPNFVm4n08BfIqemoAhN4_rA7FS-ED5PgAbQiqGvODkKP7CKL1z66XrJ3k-dJBgGNzABdU-hFBaD4bgmjZA
Bearer Token: eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo1LCJleHAiOjE2NzYwNzk2OTJ9.3fKl0k5vdx839m7qqNK81QB2Q_vV2puup9y3UxbfUW0
```

_body_

```
{
  allCustomers {
    email,
    cpf,
    id,
    uid
  }
}
```

### query allTransactions

_headers_

```
Content-Type: application/json
X-CSRF-Token: 6qxhPNFVm4n08BfIqemoAhN4_rA7FS-ED5PgAbQiqGvODkKP7CKL1z66XrJ3k-dJBgGNzABdU-hFBaD4bgmjZA
Bearer Token: eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjo1LCJleHAiOjE2NzYwNzk2OTJ9.3fKl0k5vdx839m7qqNK81QB2Q_vV2puup9y3UxbfUW0
```

_body_

```
{
  allTransactions {
    id,
    priceInCents,
    priceInDiamonds,
    transactionType,
    userId
  }
}
```
