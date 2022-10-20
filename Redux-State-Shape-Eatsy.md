```
session:{
  user:{ 
     email:"demo@aa.io"
     id:1
     username:"Demo"
   }
  shoppingcart:{[
      0:{
            id:1, item:{},quantity;1,user:{}
      }
   ]}
  purchases:[{...},{...}]
}


items:{
  1:{
      description:"Lifetime supply"
      id:1
      owner_id:1
      price:86.59
      title:"Gummies of real things"
      images:[{id:1 ,image_url:'https'},{...},{...},{...}]
      owner:{
                email:"demo@aa.io"
                id:1
                username:"Demo"
        }
      reviews:[{
                0:{ 
                description:"it's so good"
                id:1 item_id:1
                purchase_id:1
                stars:4
            }]
   }
}
reviews:{}
search:{
          5:{
              description:"it's really good."
              id:5
              images:[{...}]
              owner_id:5
              owner:{}
              price:58.91
              review:{}
              title:"lifetime supply"

           }
}
```