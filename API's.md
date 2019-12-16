This repository contains all Planiewers API's.
* [Maps API](https://github.com/Planviewer/api-client-php/wiki/Maps-Api)
* [Data API](https://github.com/Planviewer/api-client-php/wiki/Data-API)
* [Product API](https://github.com/Planviewer/api-client-php/wiki/Product-API)

The API's can be individually integrated into your projects or you can use the planviewer object to have access to all the API's from one object.

Add the use to your class or script. create an instance of the Planviewer object.


> use Planviewer/Planviewer

> $planviewer = new Planviewer($config); 

$config can contain  contains an array with your client and secret for basic authentication. 
> $config = [ 'auth' => ['<client>', '<secret>'],  ];

The Planviewer object contains all our API's. You can access the calls as follows:

> /** Access Maps API  */

> $planviewer->mapsApi>listViewers();

> /** Access Data API  */

> $planviewer->dataApi->getdataList();

> /** Access Product API  */

> $planviewer->productApi->getProducts();


Not sure how to do something? Take a look at our [examples](https://github.com/Planviewer/api-client-php/wiki/Examples).