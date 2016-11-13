# Run application on Local

### API to save shop details

URI: http://localhost:8080/rms/admin/api/v1/create
Header: Content-Type:application/json

JSON Body:   
{  
   "shopName":"<Shop Name>", //String value
   "shopAddress":{  
      "number":<Shop number>, // integer value
      "postCode":<Shop post code>  // integer value
   }
}   
 

### API to Search nearby Shop

URI: http://localhost:8080/rms/shop/search/api/v1/search??lat=<value>&lng=<value>
Parameter: lat=<double value>&lng=<double value>
JSON Body:  
{
   "shopName":"<Shop Name>",
   "shopAddress":{
       "number":<Shop number>,
       "postCode":<Shop post code>
   },
   "shopLongitude":<Shop longitude>,
   "shopLatitude":<Shop latitude>
}