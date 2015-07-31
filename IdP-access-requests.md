By default, the OpenConext WAYF only shows IdPs that are allowed to access the SP according to the ACL. However, in the ServiceRegistry you can configure a SP to show all the IdPs in the WAYF, not only the ones that are allowed access. This feature is disabled by default. 

To enable this you must add the metadata property `coin:display_unconnected_idps_wayf` and check it to `true`.

![](https://raw.githubusercontent.com/OpenConext/OpenConext/master/documentation-images/WAYF_no_access.png)