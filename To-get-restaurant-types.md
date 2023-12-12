```ts
const res = await fetch(
        `https://places.googleapis.com/v1/places/${placeId}?fields=id,displayName,formattedAddress,types&key=${process.env.NEXT_PUBLIC_GOOGLE_MAPS_API_KEY}`
      );
      const data = await res.json();
      console.log("data", data);
      /* 
        {
          displayName: {
            language: "zh-TW"
            text: "Restautant Name"
          }
          formattedAddress: "Address"
          id: "placeId"
          types: [

          ]
        }
      */
```

Get the restaurant types and then store them in the json; finally, store them in the database.