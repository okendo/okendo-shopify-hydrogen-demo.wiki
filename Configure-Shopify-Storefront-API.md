# Configure Shopify Storefront

### Overview

To connect your Hydrogen app to your Shopify storefront, you need to update the configuration in `hydrogen.config.js`.

To start off with, you will need to create a custom app in your Shopify store admin, and then create a storefront access token.

### Create a custom app with Storefront access

1. From your Shopify admin, go to **[Apps](https://www.shopify.com/admin/apps)**.
2. Click **Develop apps**.
3. Click **Create an app**.
4. In the modal window, enter the **App name** and select an **App developer**.
5. Click **Create app**.
6. Under **Configuration** tab, next to the **Storefront API integration** panel, click **Configure**.
7. Enable the following API access scopes:
**unauthenticated_read_content**, **unauthenticated_read_customers**, **unauthenticated_read_product_listings**, **unauthenticated_read_product_inventory**, **unauthenticated_read_product_pickup_locations**, **unauthenticated_read_product_tags**
    
<img width="636" alt="Untitled" src="https://user-images.githubusercontent.com/1916426/175245295-8e51e104-4fd4-4979-8987-41f56b69eb43.png">

    
8. Under **API credentials** tab, on the **Access tokens** panel, click **Install app**.
9. In the modal window, click **Install**.
10. Copy the **Storefront access token.**

<img width="634" alt="Untitled 1" src="https://user-images.githubusercontent.com/1916426/175245339-acb1d576-8e27-4fd3-aef1-b538e557dd8f.png">


### References

[https://help.shopify.com/en/manual/apps/custom-apps?shpxid=27cfbeb8-E1F5-4375-4741-0A8134F04D20#create-and-install-a-custom-app](https://help.shopify.com/en/manual/apps/custom-apps?shpxid=27cfbeb8-E1F5-4375-4741-0A8134F04D20#create-and-install-a-custom-app)