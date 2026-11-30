:original_name: css_01_0183.html

.. _css_01_0183:

Configuring the OpenSearch Dashboards Query Response Circuit Breaker
====================================================================

During query operations, OpenSearch may return extremely large response bodies, such as full index exports or high-cardinality aggregations. When the OpenSearch Dashboards backend process buffers and parses these large responses, heap memory can be quickly exhausted, causing the process to crash due to OOM (Out of Memory), which can affect all users. CSS provides the query response circuit breaker feature. When the OpenSearch Dashboards backend process receives a response, before buffering the response body, the circuit breaker estimates the heap usage based on the **content-length** field in the response header. If the estimated heap usage exceeds the configured threshold, the response is discarded and an error is returned, preventing the process from crashing.

How the Feature Works
---------------------

When the OpenSearch Dashboards backend process receives a query response, the circuit breaker determines whether to allow or block the response before buffering the response body.


.. figure:: /_static/images/en-us_image_0000002651662578.png
   :alt: **Figure 1** Query process

   **Figure 1** Query process

The circuit breaker is triggered when either of the following conditions is met. After it is triggered, the response body is discarded directly:

-  **Absolute response size limit**: The circuit breaker is triggered when **maxContentLength > 0** and **the response body's contentLength >= maxContentLength**. This indicates that the response body itself is too large and is rejected regardless of the current heap usage.
-  **Heap usage limit**: The circuit breaker is triggered when **contentLength x heapMultiplier + heapUsed > heapSizeLimit x maxPercentage**. This indicates that buffering the response is estimated to exceed the configured heap usage limit.

Key parameters are as follows:

-  **maxContentLength**: Absolute response body size limit. The circuit breaker is triggered when the response body reaches this size.
-  **contentLength**: Size of the current response body, which is the value of the **content-length** field in the HTTP response header.
-  **heapSizeLimit**: Maximum heap size of the process.
-  **heapUsed**: Current heap usage of the process.
-  **heapMultiplier**: Heap usage estimation multiplier. The default value is 4. The value of **contentLength** is multiplied by this value to estimate the heap usage after loading the response into memory. The default value of 4 is used because JSON data parsed into JavaScript objects typically consumes approximately 3 to 5 times more memory than the original text. A multiplier of 4 provides a balance between protection and resource utilization.
-  **maxPercentage**: Maximum allowed heap usage in percentage.

.. note::

   The query response circuit breaker applies to the OpenSearch Dashboards backend process and complements the OpenSearch cluster feature :ref:`Configuring Large Query Isolation <css_01_0053>`. The former protects the OpenSearch Dashboards process from oversized responses, while the latter manages large queries on the OpenSearch engine side.

Constraints
-----------

-  The OpenSearch Dashboards query response circuit breaker is supported only for OpenSearch 2.19.0 or 3.4.0 clusters (image version x.x.x_26.6.0_xxx or later). It is **enabled by default** for clusters that meet these version requirements.
-  For clusters with the security mode enabled, OpenSearch Dashboards query response circuit breaker parameters are visible and configurable only in the Global tenant.
-  Changes made in **Advanced Settings** do not take effect immediately. They are synchronized periodically in the background and take effect within 1 minute.

Logging In to the Advanced Settings Page of OpenSearch Dashboards
-----------------------------------------------------------------

#. Log in to the CSS management console.

#. In the navigation pane on the left, choose **Clusters > OpenSearch**.

#. In the cluster list, find the target cluster, and click **Dashboards** in the **Operation** column to log in to OpenSearch Dashboards.

#. (Optional) For a security-mode cluster, switch to the Global tenant before configuring OpenSearch Dashboards query response circuit breaker parameters.

   On the OpenSearch Dashboards page, click the username in the upper right corner and choose **Switch tenants**. On the **Select your tenant** page, select **Global**, and click **Confirm**.

#. In the left navigation pane, choose **Management > Dashboards Management**, and select **Advanced settings**.

Configuring OpenSearch Dashboards Query Response Circuit Breaker Parameters
---------------------------------------------------------------------------

#. On the **Settings** page, locate the **Search** module and configure the following OpenSearch Dashboards query response circuit breaker parameters.


   .. figure:: /_static/images/en-us_image_0000002651642368.png
      :alt: **Figure 2** Configuring OpenSearch Dashboards query response circuit breaker parameters

      **Figure 2** Configuring OpenSearch Dashboards query response circuit breaker parameters

   .. table:: **Table 1** Configuring OpenSearch Dashboards query response circuit breaker parameters

      +---------------------------------+-----------------+-----------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                       | Type            | Default Value   | Description                                                                                                                                                                                                                                                                                                                                |
      +=================================+=================+=================+============================================================================================================================================================================================================================================================================================================================================+
      | circuitBreaker:enabled          | Boolean         | On              | Whether to enable the OpenSearch Dashboards query response circuit breaker.                                                                                                                                                                                                                                                                |
      |                                 |                 |                 |                                                                                                                                                                                                                                                                                                                                            |
      |                                 |                 |                 | -  **On**: Enables the circuit breaker.                                                                                                                                                                                                                                                                                                    |
      |                                 |                 |                 | -  **Off**: Disables the circuit breaker. After the circuit breaker is disabled, the OpenSearch Dashboards backend process no longer blocks oversized responses. Large query responses may cause the process to crash due to OOM, affecting all users. Disable this feature only when there is no risk of large queries in your workloads. |
      +---------------------------------+-----------------+-----------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | circuitBreaker:heapMultiplier   | Integer         | 4               | Heap usage estimation multiplier used to estimate heap consumption after a response is loaded into the heap.                                                                                                                                                                                                                               |
      |                                 |                 |                 |                                                                                                                                                                                                                                                                                                                                            |
      |                                 |                 |                 | Value range: 1-10                                                                                                                                                                                                                                                                                                                          |
      +---------------------------------+-----------------+-----------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | circuitBreaker:maxContentLength | Integer         | 104857600       | Absolute response body size limit.                                                                                                                                                                                                                                                                                                         |
      |                                 |                 |                 |                                                                                                                                                                                                                                                                                                                                            |
      |                                 |                 |                 | Value range:                                                                                                                                                                                                                                                                                                                               |
      |                                 |                 |                 |                                                                                                                                                                                                                                                                                                                                            |
      |                                 |                 |                 | -  0 (no limit)                                                                                                                                                                                                                                                                                                                            |
      |                                 |                 |                 | -  1048576 (1 MB) to 1073741824 (1 GB)                                                                                                                                                                                                                                                                                                     |
      |                                 |                 |                 |                                                                                                                                                                                                                                                                                                                                            |
      |                                 |                 |                 | Unit: bytes                                                                                                                                                                                                                                                                                                                                |
      +---------------------------------+-----------------+-----------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | circuitBreaker:maxPercentage    | Float           | 1.0             | Maximum allowed heap usage in percentage.                                                                                                                                                                                                                                                                                                  |
      |                                 |                 |                 |                                                                                                                                                                                                                                                                                                                                            |
      |                                 |                 |                 | Value range: 0.1-1.0                                                                                                                                                                                                                                                                                                                       |
      |                                 |                 |                 |                                                                                                                                                                                                                                                                                                                                            |
      |                                 |                 |                 | 1.0 indicates that the entire available heap can be used.                                                                                                                                                                                                                                                                                  |
      +---------------------------------+-----------------+-----------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

#. Click **Save changes** to save the changes.

#. Wait for about 1 minute. Then run a large query to verify that the circuit breaker takes effect.

   a. On Kibana, expand the menu in the upper-left corner, and choose **Dev Tools**.

   b. Run a large query. The request fails with HTTP status code 502.


      .. figure:: /_static/images/en-us_image_0000002686613661.png
         :alt: **Figure 3** Large query

         **Figure 3** Large query

   c. In the browser, press **F12** to launch Developer Tools, switch to the **Network** tab, and check **Response**. If **Memory circuit breaker triggered** is displayed, the query response has been blocked by the circuit breaker.


      .. figure:: /_static/images/en-us_image_0000002686493901.png
         :alt: **Figure 4** Query response

         **Figure 4** Query response
