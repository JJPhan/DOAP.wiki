# Frontend Routes

My component are organized as follows:

* `Root`
   * `App`
      * `NavBar`
      * (main component will be rendered here)
      * `Footer`
****
The following routes defined in `App`, will be render components between `NavBar` and `Footer`.

* `/`
   * `Splash`
* `/login`
   * `LoginFormComponent`
* `/register`
   * `RegisterFormComponent`
* `/sneakers`
   * `SneakerIndexComponent`
     * `SneakerIndexItemComponent`
* `/sneakers/:sneakerId`
   * `SneakerComponent`
   * `ListingIndexComponent`
     * `ListingIndexItemComponent`
* `/cart`
   * `CartComponent`
      * `CartItemComponent`
* `/styles`
   * `StylesComponent`

