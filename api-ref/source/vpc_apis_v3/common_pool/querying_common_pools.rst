:original_name: ListCommonPools.html

.. _ListCommonPools:

Querying Common Pools
=====================

Function
--------

This API is used to query common pools.

URI
---

GET /v3/{project_id}/eip/publicip-pools/common-pools

.. table:: **Table 1** Path Parameters

   +-----------------+-----------------+-----------------+----------------------------+
   | Parameter       | Mandatory       | Type            | Description                |
   +=================+=================+=================+============================+
   | project_id      | Yes             | String          | -  Definition: Project ID. |
   |                 |                 |                 |                            |
   |                 |                 |                 |    -  Range: N/A           |
   |                 |                 |                 |                            |
   |                 |                 |                 | Maximum: **32**            |
   +-----------------+-----------------+-----------------+----------------------------+

.. table:: **Table 2** Query Parameters

   +---------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter           | Mandatory       | Type            | Description                                                                                                                         |
   +=====================+=================+=================+=====================================================================================================================================+
   | fields              | No              | String          | -  Definition: Query field. Format: "fields=id&fields=name&.."                                                                      |
   |                     |                 |                 |                                                                                                                                     |
   |                     |                 |                 | -  Supported fields: **id**, **name**, **status**, **type**, **used**, **allow_share_bandwidth_types**, and **public_border_group** |
   |                     |                 |                 |                                                                                                                                     |
   |                     |                 |                 | Minimum: **0**                                                                                                                      |
   |                     |                 |                 |                                                                                                                                     |
   |                     |                 |                 | Maximum: **1024**                                                                                                                   |
   +---------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------+
   | name                | No              | String          | -  Definition: Common pool name.                                                                                                    |
   |                     |                 |                 |                                                                                                                                     |
   |                     |                 |                 | Minimum: **0**                                                                                                                      |
   |                     |                 |                 |                                                                                                                                     |
   |                     |                 |                 | Maximum: **36**                                                                                                                     |
   +---------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------+
   | public_border_group | No              | String          | -  Definition: Whether it is a central or an edge common pool.                                                                      |
   |                     |                 |                 |                                                                                                                                     |
   |                     |                 |                 | Minimum: **0**                                                                                                                      |
   |                     |                 |                 |                                                                                                                                     |
   |                     |                 |                 | Maximum: **64**                                                                                                                     |
   +---------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------+
   | limit               | No              | String          | -  Definition: Number of resources returned on each page.                                                                           |
   |                     |                 |                 |                                                                                                                                     |
   |                     |                 |                 | -  Range: 1 to 2000                                                                                                                 |
   +---------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------+
   | marker              | No              | String          | -  Definition: Start resource ID of pagination query. If the parameter is left blank, only resources on the first page are queried. |
   |                     |                 |                 |                                                                                                                                     |
   |                     |                 |                 | Minimum: **0**                                                                                                                      |
   |                     |                 |                 |                                                                                                                                     |
   |                     |                 |                 | Maximum: **36**                                                                                                                     |
   +---------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------+

Request Parameters
------------------

None

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 3** Response body parameters

   +-----------------------+----------------------------------------------------------------------------------------------------------------+----------------------------+
   | Parameter             | Type                                                                                                           | Description                |
   +=======================+================================================================================================================+============================+
   | common_pools          | Array of :ref:`CommonPoolDict <listcommonpools__en-us_topic_0000002485367266_response_commonpooldict>` objects | Definition: Common pools   |
   |                       |                                                                                                                |                            |
   |                       |                                                                                                                | Array Length: **0 - 9999** |
   +-----------------------+----------------------------------------------------------------------------------------------------------------+----------------------------+
   | request_id            | String                                                                                                         | Request ID.                |
   +-----------------------+----------------------------------------------------------------------------------------------------------------+----------------------------+

.. _listcommonpools__en-us_topic_0000002485367266_response_commonpooldict:

.. table:: **Table 4** CommonPoolDict

   +-----------------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter                   | Type                  | Description                                                                                                                                                 |
   +=============================+=======================+=============================================================================================================================================================+
   | name                        | String                | -  Common pool name                                                                                                                                         |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | Minimum: **0**                                                                                                                                              |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | Maximum: **36**                                                                                                                                             |
   +-----------------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | status                      | String                | -  Definition: Common pool status.                                                                                                                          |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | -  Constraints: N/A                                                                                                                                         |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | -  Range:                                                                                                                                                   |
   |                             |                       |                                                                                                                                                             |
   |                             |                       |    -  **ACTIVE**: IP addresses in the common pool can be purchased.                                                                                         |
   |                             |                       |                                                                                                                                                             |
   |                             |                       |    -  **SOLDOUT**: IP addresses in the common pool have been sold out.                                                                                      |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | -  Default Value: N/A                                                                                                                                       |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | -  Maximum length: 36                                                                                                                                       |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | -  Minimum length: 0                                                                                                                                        |
   +-----------------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | type                        | String                | -  Definition: Type of a common pool.                                                                                                                       |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | -  Constraints: N/A                                                                                                                                         |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | -  Range: All common pool types                                                                                                                             |
   |                             |                       |                                                                                                                                                             |
   |                             |                       |    -  **5_bgp**: dynamic BGP EIP pool                                                                                                                       |
   |                             |                       |                                                                                                                                                             |
   |                             |                       |    -  **5_sbgp**: static BGP EIP pool                                                                                                                       |
   |                             |                       |                                                                                                                                                             |
   |                             |                       |    -  **5_testbgp**: IP address test pool                                                                                                                   |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | -  Default Value: N/A                                                                                                                                       |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | Minimum: **0**                                                                                                                                              |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | Maximum: **36**                                                                                                                                             |
   +-----------------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | used                        | Integer               | -  Number of used IP addresses                                                                                                                              |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | Minimum: **0**                                                                                                                                              |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | Maximum: **99999**                                                                                                                                          |
   +-----------------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | public_border_group         | String                | -  Definition: Whether the resource is in a central region or an edge site.                                                                                 |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | -  Range: The value can be **center** or an edge site name.                                                                                                 |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | Minimum: **1**                                                                                                                                              |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | Maximum: **64**                                                                                                                                             |
   +-----------------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | id                          | String                | -  Definition: Common pool ID. The parameter is not displayed by default.                                                                                   |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | Minimum: **36**                                                                                                                                             |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | Maximum: **36**                                                                                                                                             |
   +-----------------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | allow_share_bandwidth_types | Array of strings      | -  Definition: Types of the shared bandwidth that an EIP can be added to. If this parameter is left blank, the EIP cannot be added to any shared bandwidth. |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | -  Constraints: The EIP can be added only to the shared bandwidth of these types.                                                                           |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | Maximum: **64**                                                                                                                                             |
   |                             |                       |                                                                                                                                                             |
   |                             |                       | Array Length: **0 - 9999**                                                                                                                                  |
   +-----------------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------+

Example Requests
----------------

Query common pools. You can filter common pools based on the **query** field.

.. code-block:: text

   GET https://{Endpoint}/v3/{project_id}/eip/publicip-pools/common-pools?name=5_bgp

Example Responses
-----------------

**Status code: 200**

.. code-block::

   {
     "common_pools" : [ {
       "name" : "5_bgp",
       "status" : "active",
       "type" : "bgp",
       "used" : 99,
       "public_border_group" : "center",
       "allow_share_bandwidth_types" : [ "share" ]
     } ],
     "request_id" : "4a06c169-cc67-4d94-a786-2d70ef09b100"
   }

Status Codes
------------

=========== ====================================
Status Code Description
=========== ====================================
200         Normal response to the GET operation
=========== ====================================

Error Codes
-----------

See :ref:`Error Codes <vpc_api_0003>`.
