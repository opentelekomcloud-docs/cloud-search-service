:original_name: css_01_0313.html

.. _css_01_0313:

Configuring Custom Dictionaries
===============================

In daily search scenarios, OpenSearch's built-in dictionaries often fail to recognize domain-specific terms. Such terms may be split into separate words (or separate characters in Chinese), resulting in low search recall and inaccurate results. Additionally, meaningless high-frequency words (such as stop words), if not filtered out, can introduce noise and reduce search efficiency. Furthermore, when users search for "cell phone", they may expect documents containing synonyms such as "mobile phone" to also be returned, but built-in dictionaries do not support synonym expansion. To address these issues, CSS provides the IK analysis plugin (analysis-ik) and dynamic synonym plugin (analysis-dynamic-synonym). By configuring custom dictionaries, you can enable OpenSearch to accurately recognize domain-specific terms, filter irrelevant words, and expand synonyms, delivering a smarter search experience tailored to business use cases.

How the Feature Works
---------------------

Dictionaries are core resources that guide analyzers in recognizing special terms. CSS supports the following three types of dictionaries:

-  Main word dictionary: Defines special terms that should be recognized as independent terms rather than split into separate words by the analyzer.
-  Stop word dictionary: Defines meaningless words that should be filtered out in order to reduce noise.
-  Synonym dictionary: Defines groups of semantically equivalent terms to enable synonym-based search expansion.

Dictionaries take effect only when used together with analyzers. CSS provides a built-in standard analyzer, IK analyzers, and a synonym filter. IK analyzers are implemented through the IK analysis plugin, and the synonym filter is implemented through the dynamic synonym plugin. :ref:`Table 1 <en-us_topic_0000001955726542__table20287058144412>` describes the mapping between dictionaries and analyzers.

.. _en-us_topic_0000001955726542__table20287058144412:

.. table:: **Table 1** Mapping between dictionaries and analyzers

   +-----------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------+
   | Analyzer              | Description                                                                                                                                             | Dictionary Dependency                                                                                                      |
   +=======================+=========================================================================================================================================================+============================================================================================================================+
   | Default analyzer:     | A standard analyzer based on Unicode text segmentation. It automatically converts text to lowercase and splits Chinese text into individual characters. | No dictionary required                                                                                                     |
   |                       |                                                                                                                                                         |                                                                                                                            |
   | Standard Analyzer     | -  Advantage: Simple configuration; no dictionary maintenance required.                                                                                 |                                                                                                                            |
   |                       | -  Disadvantage: Poor performance in Chinese segmentation.                                                                                              |                                                                                                                            |
   |                       | -  Applicable scenario: Indexing Western languages or scenarios with low requirements for Chinese text analysis.                                        |                                                                                                                            |
   +-----------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------+
   | IK Analyzer           | A coarse-grained analyzer that generates only the most reasonable segmentation results without enumerating all possible combinations.                   | Requires main word and stop word dictionaries (built-in dictionaries are provided; custom dictionaries are also supported) |
   |                       |                                                                                                                                                         |                                                                                                                            |
   | ik_smart              | -  Example: Text is segmented into the most likely word combinations rather than all possible combinations.                                             |                                                                                                                            |
   |                       | -  Advantage: Provides good Chinese text segmentation, reduces noise, and improves search precision.                                                    |                                                                                                                            |
   |                       | -  Disadvantage: May miss some less commonly used terms or word combinations.                                                                           |                                                                                                                            |
   |                       | -  Applicable scenario: Query analysis during the search phase.                                                                                         |                                                                                                                            |
   +-----------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------+
   | IK Analyzer           | A fine-grained analyzer that enumerates all possible word combinations and generates the finest-grained segmentation results.                           | Requires main word and stop word dictionaries (built-in dictionaries are provided; custom dictionaries are also supported) |
   |                       |                                                                                                                                                         |                                                                                                                            |
   | ik_max_word           | -  Example: Text is segmented into all possible word combinations.                                                                                      |                                                                                                                            |
   |                       | -  Advantage: Provides good Chinese segmentation, covers more term combinations, and improves search recall.                                            |                                                                                                                            |
   |                       | -  Disadvantage: Increases index size and slightly reduces write performance.                                                                           |                                                                                                                            |
   |                       | -  Applicable scenario: Index building for full-text search during data ingestion.                                                                      |                                                                                                                            |
   +-----------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------+
   | Synonym filter        | A synonym expansion filter that dynamically loads synonym dictionaries and performs semantic expansion or correction on segmentation results.           | Requires a synonym dictionary (supports custom dictionaries only)                                                          |
   |                       |                                                                                                                                                         |                                                                                                                            |
   | dynamic_synonym       | -  Example: Searching for **cell phone** also returns documents containing **mobile phone** and **mobile device**.                                      |                                                                                                                            |
   |                       | -  Advantage: Enables synonym expansion search and improves search recall.                                                                              |                                                                                                                            |
   |                       | -  Disadvantage: Must be used together with the standard analyzer or IK analyzer.                                                                       |                                                                                                                            |
   |                       | -  Applicable scenarios: Semantic expansion search and term correction.                                                                                 |                                                                                                                            |
   +-----------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------------------------------------------------------+

.. caution::

   The IK Analyzer is designed primarily for Chinese text. When used to analyze English text, only the following special characters are treated as regular characters and preserved: # & + - . @ \_. Other special characters are treated as segmentation points where text can be split into different parts. Example:

   -  **access address: example@domain.com** is split into **access,address,example@domain.com**.
   -  **set the parameter value to user|domain** is split into **set,parameter,value,user,domain**. (**the** and **to** are in the built-in Static Stop Word Dictionary and are filtered out during word segmentation.)

How Custom Dictionaries Work
----------------------------

The workflow of custom dictionaries is as follows:

#. **Dictionary loading**: After uploading dictionary files to an OBS bucket, configure the dictionaries for the cluster. The system then loads the dictionaries to all nodes in the cluster.
#. **Main word dictionary matching**: The analyzer first matches entries in the main word dictionary and keeps matched entries as complete terms during segmentation, preventing special terms from being split.
#. **Stop word filtering**: Entries matching the stop word dictionary in the segmentation results are discarded and are not indexed.
#. **Synonym expansion**: The segmentation results are processed by the synonym filter. Entries matching the synonym dictionary are expanded into additional synonym terms to enable semantic expansion search.
#. **Scope of update**: After a dictionary is updated, newly written data is automatically analyzed using the new dictionary. Historical index data is not rebuilt automatically. To re-analyze historical data using the updated dictionary, manually run the **\_update_by_query** command.

Dictionary File Specifications
------------------------------

Prepare dictionary files according to the following specifications. Files that do not meet these requirements will fail to be loaded.

.. table:: **Table 2** Dictionary file specifications

   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Item                              | Requirement                                                                                                                                                                                                                               |
   +===================================+===========================================================================================================================================================================================================================================+
   | File format                       | **.txt**                                                                                                                                                                                                                                  |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | File encoding                     | UTF-8 without BOM                                                                                                                                                                                                                         |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Content format                    | -  Main word and stop word dictionaries: One term per line. Example:                                                                                                                                                                      |
   |                                   |                                                                                                                                                                                                                                           |
   |                                   |    .. code-block::                                                                                                                                                                                                                        |
   |                                   |                                                                                                                                                                                                                                           |
   |                                   |       cloud computing                                                                                                                                                                                                                     |
   |                                   |       search engine                                                                                                                                                                                                                       |
   |                                   |                                                                                                                                                                                                                                           |
   |                                   | -  Synonym dictionary: One synonym group per line. Use commas (**,**) to separate bidirectional synonyms, and **=>** to separate unidirectional synonyms. Example:                                                                        |
   |                                   |                                                                                                                                                                                                                                           |
   |                                   |    .. code-block::                                                                                                                                                                                                                        |
   |                                   |                                                                                                                                                                                                                                           |
   |                                   |       happy,glad,pleased                                                                                                                                                                                                                  |
   |                                   |       cell phone=>mobile phone                                                                                                                                                                                                            |
   |                                   |                                                                                                                                                                                                                                           |
   |                                   |    With bidirectional synonyms, searching for **happy** returns documents containing **happy**, **glad**, and **pleased**. With unidirectional synonyms, searching for **cell phone** only returns documents containing **mobile phone**. |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | English terms                     | Must be in lowercase.                                                                                                                                                                                                                     |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | File size                         | Maximum 100 MB per file.                                                                                                                                                                                                                  |
   +-----------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Prerequisites
-------------

-  The target cluster is in the **Available** state and has no ongoing tasks.

-  The account you are using has the following permissions (choose **Permissions** > **Policies/Roles** on the IAM console to check your permissions):

   -  Permission to configure custom dictionaries:

      .. code-block::

         "css:IKThesaurus:*"

   -  To update dictionaries, the account must also have read access to the OBS bucket and objects:

      .. code-block::

         obs:bucket:getBucketLocation
         obs:bucket:getBucketStoragePolicy
         obs:bucket:listAllMyBuckets
         obs:object:getObject

   -  If the OBS bucket uses SSE-KMS encryption, the following KMS permissions are also required:

      .. code-block::

         "kms:cmk:create",
         "kms:dek:create",
         "kms:cmk:get",
         "kms:dek:decrypt",
         "kms:cmk:list"

-  To update dictionaries, prepare dictionary files that comply with the required format and upload them to an OBS bucket. For details, see *Object Storage Service (OBS) User Guide*.

   The OBS bucket must be in the same region as the CSS cluster, and its storage class must be **Standard**.

Accessing the Custom Dictionary Configuration Page
--------------------------------------------------

#. Log in to the CSS management console.
#. In the navigation pane on the left, choose **Clusters > OpenSearch**.
#. In the cluster list, click the name of the target cluster. The cluster information page is displayed.
#. Choose **Cluster Settings > Custom Word Dictionaries**.


Configuring Custom Dictionaries
-------------------------------

If built-in dictionaries do not meet your business requirements for text analysis, you can configure custom dictionaries.

#. On the Custom Word Dictionaries tab, configure custom dictionaries as required.

   .. table:: **Table 3** Configuring custom dictionaries

      +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                                                                                          |
      +===================================+======================================================================================================================================================================================================================================+
      | OBS Bucket                        | Select the OBS bucket that stores the dictionary file. This parameter is required only when you update dictionaries.                                                                                                                 |
      |                                   |                                                                                                                                                                                                                                      |
      |                                   | If no OBS buckets meet your requirements, click **Create Bucket** to go to the OBS console and create one. For details, see `Creating a Bucket <https://docs.otc.t-systems.com/en-us/usermanual/obs/en-us_topic_0045853662.html>`__. |
      +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Main Word Dictionary              | A custom collection of main words. It is empty initially.                                                                                                                                                                            |
      |                                   |                                                                                                                                                                                                                                      |
      |                                   | -  Default value: **No Update**, meaning not to configure this dictionary.                                                                                                                                                           |
      |                                   | -  To create a custom dictionary or update an existing one, choose **Update > Select**, select a dictionary file that complies with the required format from the OBS bucket, and click **OK**.                                       |
      |                                   | -  To delete a dictionary, click **Do Not Use**.                                                                                                                                                                                     |
      +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Stop Word Dictionary              | A custom collection of stop words. It is empty initially.                                                                                                                                                                            |
      |                                   |                                                                                                                                                                                                                                      |
      |                                   | -  Default value: **No Update**, meaning not to configure this dictionary.                                                                                                                                                           |
      |                                   | -  To create a custom dictionary or update an existing one, choose **Update > Select**, select a dictionary file that complies with the required format from the OBS bucket, and click **OK**.                                       |
      |                                   | -  To delete a dictionary, click **Do Not Use**.                                                                                                                                                                                     |
      +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Synonym Dictionary                | A custom collection of synonyms. It is empty initially.                                                                                                                                                                              |
      |                                   |                                                                                                                                                                                                                                      |
      |                                   | -  Default value: **No Update**, meaning not to configure this dictionary.                                                                                                                                                           |
      |                                   | -  To create a custom dictionary or update an existing one, choose **Update > Select**, select a dictionary file that complies with the required format from the OBS bucket, and click **OK**.                                       |
      |                                   | -  To delete a dictionary, click **Do Not Use**.                                                                                                                                                                                     |
      +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

#. Click **Save**. In the displayed dialog box, click **OK** to start updating dictionaries.

   The dictionary configuration information is displayed below. Wait for approximately 1 minute. If the dictionary status changes from **Updating** to **Successful**, the dictionary update is complete.

#. (Optional) After a dictionary is updated, newly written data uses the updated dictionary for analysis. Historical index data is not rebuilt automatically. To re-analyze and re-index historical data, manually run the following command:

   .. code-block:: text

      POST /{my_index}/_update_by_query

Updating Built-in Dictionaries
------------------------------

You can update built-in dictionaries if you need to modify or disable them.

#. On the **Custom Word Dictionaries** page, toggle on the switch next to **Modify Preset Word Dictionaries**.

   .. caution::

      If **Modify Preset Word Dictionaries** is not displayed, the current cluster version does not support built-in dictionary updates. In this case, you are advised to upgrade the cluster version or create a new cluster and then migrate data to it.

#. Update built-in dictionaries as required.

   .. table:: **Table 4** Updating built-in dictionaries

      +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                                                                                          |
      +===================================+======================================================================================================================================================================================================================================+
      | OBS Bucket                        | Select the OBS bucket that stores the dictionary file. This parameter is required only when you update dictionaries.                                                                                                                 |
      |                                   |                                                                                                                                                                                                                                      |
      |                                   | If no OBS buckets meet your requirements, click **Create Bucket** to go to the OBS console and create one. For details, see `Creating a Bucket <https://docs.otc.t-systems.com/en-us/usermanual/obs/en-us_topic_0045853662.html>`__. |
      +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Static Main Word Dictionary       | A built-in collection of commonly used main words.                                                                                                                                                                                   |
      |                                   |                                                                                                                                                                                                                                      |
      |                                   | -  Default value: **No Update**, meaning not to configure this dictionary.                                                                                                                                                           |
      |                                   | -  To update this dictionary, choose **Update > Select**, select a dictionary file that complies with the required format from the OBS bucket, and click **OK**.                                                                     |
      |                                   | -  To delete this dictionary, click **Do Not Use**.                                                                                                                                                                                  |
      +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Static Stop Word Dictionary       | A built-in collection of commonly used stop words.                                                                                                                                                                                   |
      |                                   |                                                                                                                                                                                                                                      |
      |                                   | -  Default value: **No Update**, meaning not to configure this dictionary.                                                                                                                                                           |
      |                                   | -  To update this dictionary, choose **Update > Select**, select a dictionary file that complies with the required format from the OBS bucket, and click **OK**.                                                                     |
      |                                   | -  To delete this dictionary, click **Do Not Use**.                                                                                                                                                                                  |
      +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Extra Main Word Dictionary        | A built-in collection of uncommon main words.                                                                                                                                                                                        |
      |                                   |                                                                                                                                                                                                                                      |
      |                                   | -  Default value: **No Update**, meaning not to configure this dictionary.                                                                                                                                                           |
      |                                   | -  To update this dictionary, choose **Update > Select**, select a dictionary file that complies with the required format from the OBS bucket, and click **OK**.                                                                     |
      |                                   | -  To delete this dictionary, click **Do Not Use**.                                                                                                                                                                                  |
      +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Extra Stop Word Dictionary        | A built-in collection of uncommon stop words.                                                                                                                                                                                        |
      |                                   |                                                                                                                                                                                                                                      |
      |                                   | -  Default value: **No Update**, meaning not to configure this dictionary.                                                                                                                                                           |
      |                                   | -  To update this dictionary, choose **Update > Select**, select a dictionary file that complies with the required format from the OBS bucket, and click **OK**.                                                                     |
      |                                   | -  To delete this dictionary, click **Do Not Use**.                                                                                                                                                                                  |
      +-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

#. Click **Save**. In the displayed dialog box, click **OK** to start updating dictionaries.

   The dictionary configuration information is displayed below. Wait for approximately 1 minute. If the dictionary status changes from **Updating** to **Restart required**, the dictionary update is complete.

#. Click **Restart** in the upper-right corner of the page to restart the cluster and apply changes made to the built-in dictionaries. For details, see :ref:`Restarting a Cluster <css_01_0014>`.

#. (Optional) After a dictionary is updated, newly written data uses the updated dictionary for analysis. Historical index data is not rebuilt automatically. To re-analyze and re-index historical data, manually run the following command:

   .. code-block:: text

      POST /{my_index}/_update_by_query

Verifying Main Word and Stop Word Dictionaries
----------------------------------------------

After configuring the main word dictionary and stop word dictionary, you can use the /_analyze API to test the text segmentation results.

Scenario: The custom main word dictionary and stop word dictionary have been configured with the necessary main words and stop words.

#. On the **Custom Word Dictionaries** page, click **Dashboards** in the upper-right corner to log in to OpenSearch Dashboards.
#. On OpenSearch Dashboards, expand the menu in the upper-left corner, and choose **Dev Tools**.
#. Run the following commands to check the segmentation results of **ik_smart** and **ik_max_word**:

   -  **ik_smart (coarse-grained) segmentation**

      Example request:

      .. code-block:: text

         POST /_analyze
         {
           "analyzer":"ik_smart",
           "text":"Sample Chinese text"
         }

      Expected result: The main words in the provided text are recognized as independent terms, and stop words are filtered out.

      .. code-block::

         {
           "tokens": [
             {
               "token": "main_word_1",
               "start_offset": 0,
               "end_offset": 4,
               "type": "CN_WORD",
               "position": 0
             },
             {
               "token": "main_word_2",
               "start_offset": 5,
               "end_offset": 8,
               "type": "CN_WORD",
               "position": 1
             }
           ]
         }

   -  **ik_max_word (fine-grained) segmentation**

      Example request:

      .. code-block:: text

         POST /_analyze
         {
           "analyzer":"ik_max_word",
           "text":"Sample Chinese text"
         }

      Expected result: The main words in the provided text are segmented into multiple possible terms, and stop words are filtered out.

      .. code-block::

         {
           "tokens": [
             { "token": "word_1", "start_offset": 0, "end_offset": 4, "type": "CN_WORD", "position": 0 },
             { "token": "word_2", "start_offset": 0, "end_offset": 2, "type": "CN_WORD", "position": 1 },
             { "token": "word_3", "start_offset": 0, "end_offset": 1, "type": "CN_WORD", "position": 2 },
             { "token": "word_4", "start_offset": 1, "end_offset": 3, "type": "CN_WORD", "position": 3 },
             { "token": "word_5", "start_offset": 2, "end_offset": 4, "type": "CN_WORD", "position": 4 },
             { "token": "word_6", "start_offset": 3, "end_offset": 4, "type": "CN_WORD", "position": 5 },
             { "token": "word_7", "start_offset": 5, "end_offset": 8, "type": "CN_WORD", "position": 6 },
             { "token": "word_8", "start_offset": 5, "end_offset": 7, "type": "CN_WORD", "position": 7 },
             { "token": "word_9", "start_offset": 6, "end_offset": 8, "type": "CN_WORD", "position": 8 },
             { "token": "word_10", "start_offset": 7, "end_offset": 8, "type": "CN_WORD", "position": 9 }
           ]
         }

Verifying Synonym Expansion
---------------------------

After configuring the synonym dictionary, you can test the dictionary through synonym search.

Scenario: The synonym dictionary contains synonyms "happy, glad".

#. On the **Custom Word Dictionaries** page, click **Dashboards** in the upper-right corner to log in to OpenSearch Dashboards.

#. On OpenSearch Dashboards, expand the menu in the upper-left corner, and choose **Dev Tools**.

#. Run the following command to create the **test** index and configure the synonym filter.

   .. code-block:: text

      PUT test
      {
          "settings": {
              "analysis": {
                  "filter": {
                      "my_synonym": {
                          "type": "dynamic_synonym"
                      }
                  },
                  "analyzer": {
                      "ik_synonym": {
                          "filter": [
                              "my_synonym"
                          ],
                          "type": "custom",
                          "tokenizer": "ik_smart"
                      }
                  }
              }
          },
          "mappings": {
              "properties": {
                  "desc": {
                      "type": "text",
                      "analyzer": "ik_synonym"
                  }
              }
          }
      }

#. Run the following command to verify synonym filter configuration.

   .. code-block:: text

      GET /test/_analyze
      {
        "analyzer": "ik_synonym",
        "text": ["I'm very happy"]
      }

   Expected result: Although the text uses "happy", the segmentation results also contain "glad" based on the synonym mapping.

   .. code-block::

      {
        "tokens": [
          { "token": "I'm", "start_offset": 0, "end_offset": 2, "type": "CN_WORD", "position": 0 },
          { "token": "happy", "start_offset": 2, "end_offset": 4, "type": "CN_WORD", "position": 1 },
          { "token": "glad", "start_offset": 2, "end_offset": 4, "type": "SYNONYM", "position": 1 }
        ]
      }

Preset Dictionaries
-------------------

To help you quickly get started with the IK analyzer, CSS provides four built-in dictionaries, as listed in :ref:`Table 5 <en-us_topic_0000001955726542__en-us_topic_0000002322106577_table116683261309>`. **If these preset main word and stop word dictionaries already meet your requirements, there is no need to configure custom dictionaries.**

.. _en-us_topic_0000001955726542__en-us_topic_0000002322106577_table116683261309:

.. table:: **Table 5** Preset dictionaries

   +-----------------------------+------------------------------------------------------------------------------+---------------------------------------------------------------------------------+
   | Preset Dictionary           | Description                                                                  | Download URL                                                                    |
   +=============================+==============================================================================+=================================================================================+
   | Static main word dictionary | A collection of common main words (default main words of the IK analyzer)    | https://github.com/infinilabs/analysis-ik/blob/master/config/main.dic           |
   +-----------------------------+------------------------------------------------------------------------------+---------------------------------------------------------------------------------+
   | Static stop word dictionary | A collection of common stop words (default stop words of the IK analyzer)    | https://github.com/infinilabs/analysis-ik/blob/master/config/stopword.dic       |
   +-----------------------------+------------------------------------------------------------------------------+---------------------------------------------------------------------------------+
   | Extra main word dictionary  | A collection of uncommon main words (extended main words of the IK analyzer) | https://github.com/infinilabs/analysis-ik/blob/master/config/extra_main.dic     |
   +-----------------------------+------------------------------------------------------------------------------+---------------------------------------------------------------------------------+
   | Extra stop word dictionary  | A collection of uncommon stop words (extended stop words of the IK analyzer) | https://github.com/infinilabs/analysis-ik/blob/master/config/extra_stopword.dic |
   +-----------------------------+------------------------------------------------------------------------------+---------------------------------------------------------------------------------+
