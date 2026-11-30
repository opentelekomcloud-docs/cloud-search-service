:original_name: css_01_0108.html

.. _css_01_0108:

Connecting to a Cluster Through Kibana
======================================

Kibana is the official data visualization and exploration platform for Elasticsearch. It enables in-depth data analysis and interactive visualization. In CSS, Kibana is pre-built for each Elasticsearch cluster. You can start Kibana in one click, without installing anything. Kibana offers a comprehensive suite of dashboard features and visualization tools. It seamlessly integrates Elasticsearch's analytical capabilities, supporting the full analytics process from data exploration to actionable business insights.

CSS's Kibana supports multiple access methods. Steps needed to log in to an Elasticsearch cluster vary depending on the access method you choose. See :ref:`Table 1 <en-us_topic_0000001965497073__table123121443185113>`.

.. _en-us_topic_0000001965497073__table123121443185113:

.. table:: **Table 1** Methods for logging in to an Elasticsearch cluster through Kibana

   +-----------------------------------------------------+------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Kibana Access Method                                | Constraints                                                                        | Details                                                                                                                                                              |
   +=====================================================+====================================================================================+======================================================================================================================================================================+
   | One-click access to Kibana from the service console | N/A                                                                                | :ref:`Logging In to an Elasticsearch Cluster by Accessing Kibana Through the Console <en-us_topic_0000001965497073__en-us_topic_0000001428595166_section3544291266>` |
   +-----------------------------------------------------+------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Accessing Kibana using a private network address    | The client that accesses Kibana must be able to reach Kibana's private IP address. | :ref:`Logging In to an Elasticsearch Cluster by Accessing Kibana Using a Private Network Address <en-us_topic_0000001965497073__section207611526916>`                |
   +-----------------------------------------------------+------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Constraints on Kibana Usage
---------------------------

-  You can customize the username, role name, and tenant name in Kibana.

.. _en-us_topic_0000001965497073__en-us_topic_0000001428595166_section3544291266:

Logging In to an Elasticsearch Cluster by Accessing Kibana Through the Console
------------------------------------------------------------------------------

#. Log in to the CSS management console.
#. In the navigation pane on the left, choose **Clusters > Elasticsearch**.
#. In the cluster list, find the target cluster, and click **Kibana** in the **Operation** column to log in to the Kibana console.

   -  Non-security cluster: The Kibana console is displayed without asking for a username and password.
   -  Security cluster: Enter the username and password on the login page and click **Log In** to log in to the Kibana console. The default username is **admin** and the password is the one specified during cluster creation.

#. After the login is successful, you can access the cluster through Kibana.

.. _en-us_topic_0000001965497073__section207611526916:

Logging In to an Elasticsearch Cluster by Accessing Kibana Using a Private Network Address
------------------------------------------------------------------------------------------

.. caution::

   The client that accesses Kibana must be able to reach Kibana's private IP address.

#. Log in to the CSS management console.

#. In the navigation pane on the left, choose **Clusters > Elasticsearch**.

#. In the cluster list, click the name of the target cluster. The cluster information page is displayed.

#. Select the **Overview** tab. In the **Network Information** area, record **Private IPv4 Address**.

#. Obtain Kibana's private IP address.

   By changing the port number in the cluster's private IP address from **9200** to **5601**, you get Kibana's private IP address. For example, if the cluster's private IPv4 address is **xx.xx.xx.xx:9200**, the private IP address of Kibana is **xx.xx.xx.xx:5601**.

#. (Optional) Configure a return route. To enable a client to access the cluster's Kibana console across different VPCs, configure a route for the Elasticsearch cluster.

   a. Connect the client and Kibana through a Direct Connect or VPC peering connection.

   b. Configure the route connecting the Elasticsearch cluster and the client.

      On the **Overview** tab, find **Cluster Route** in the **Network Information** area, and click **Add Route** under it. In the displayed dialog box, set **IP Address** and **Subnet Mask**.

#. Access Kibana.

   -  If the security mode is enabled for an Elasticsearch cluster, the Kibana access address is **https://{Kibana private network address}**, for example, **https://xx.xx.xx.xx:5601**.
   -  If the security mode is disabled, the Kibana access address is **http://{Kibana private network address}**, for example, **http://xx.xx.xx.xx:5601**.
