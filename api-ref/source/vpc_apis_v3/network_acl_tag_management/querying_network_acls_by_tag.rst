:original_name: ListFirewallsByTags.html

.. _ListFirewallsByTags:

Querying Network ACLs by Tag
============================

Function
--------

This API is used to query network ACLs by tag.

URI
---

POST /v3/{project_id}/firewalls/resource-instances/filter

.. table:: **Table 1** Path Parameters

   +-----------------+-----------------+-----------------+-------------------+
   | Parameter       | Mandatory       | Type            | Description       |
   +=================+=================+=================+===================+
   | project_id      | Yes             | String          | **Definition**    |
   |                 |                 |                 |                   |
   |                 |                 |                 | Project ID.       |
   |                 |                 |                 |                   |
   |                 |                 |                 | **Constraints**   |
   |                 |                 |                 |                   |
   |                 |                 |                 | N/A               |
   |                 |                 |                 |                   |
   |                 |                 |                 | **Range**         |
   |                 |                 |                 |                   |
   |                 |                 |                 | N/A               |
   |                 |                 |                 |                   |
   |                 |                 |                 | **Default Value** |
   |                 |                 |                 |                   |
   |                 |                 |                 | N/A               |
   +-----------------+-----------------+-----------------+-------------------+

.. table:: **Table 2** Query Parameters

   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                           |
   +=================+=================+=================+=======================================================================================+
   | limit           | No              | Integer         | **Definition**                                                                        |
   |                 |                 |                 |                                                                                       |
   |                 |                 |                 | Number of records returned by a query.                                                |
   |                 |                 |                 |                                                                                       |
   |                 |                 |                 | **Constraints**                                                                       |
   |                 |                 |                 |                                                                                       |
   |                 |                 |                 | N/A                                                                                   |
   |                 |                 |                 |                                                                                       |
   |                 |                 |                 | **Range**                                                                             |
   |                 |                 |                 |                                                                                       |
   |                 |                 |                 | 1 to 1000                                                                             |
   |                 |                 |                 |                                                                                       |
   |                 |                 |                 | **Default Value**                                                                     |
   |                 |                 |                 |                                                                                       |
   |                 |                 |                 | 1000                                                                                  |
   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------+
   | offset          | No              | Integer         | **Definition**                                                                        |
   |                 |                 |                 |                                                                                       |
   |                 |                 |                 | Index offset. The query starts from the next piece of data indexed by this parameter. |
   |                 |                 |                 |                                                                                       |
   |                 |                 |                 | **Constraints**                                                                       |
   |                 |                 |                 |                                                                                       |
   |                 |                 |                 | The value must be a non-negative integer.                                             |
   |                 |                 |                 |                                                                                       |
   |                 |                 |                 | **Range**                                                                             |
   |                 |                 |                 |                                                                                       |
   |                 |                 |                 | N/A                                                                                   |
   |                 |                 |                 |                                                                                       |
   |                 |                 |                 | **Default Value**                                                                     |
   |                 |                 |                 |                                                                                       |
   |                 |                 |                 | **0**: The query starts from the first data record.                                   |
   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------+

Request Parameters
------------------

.. table:: **Table 3** Request body parameters

   +-----------------+-----------------+------------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type                                                                   | Description                                                                                                                                    |
   +=================+=================+========================================================================+================================================================================================================================================+
   | matches         | No              | Array of :ref:`Match <listfirewallsbytags__request_match>` objects     | **Definition**                                                                                                                                 |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | Search criteria. This parameter specifies the key-value pair to be matched in the query.                                                       |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | **Constraints**                                                                                                                                |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | -  The key is a dictionary value, and the value range is fixed.                                                                                |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | -  Duplicate keys or unsupported keys are not allowed.                                                                                         |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | -  Currently, the key can only be set to **resource_name**.                                                                                    |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | **Range**                                                                                                                                      |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | N/A                                                                                                                                            |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | **Default Value**                                                                                                                              |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | N/A                                                                                                                                            |
   +-----------------+-----------------+------------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------+
   | tags            | No              | Array of :ref:`ListTag <listfirewallsbytags__request_listtag>` objects | **Definition**                                                                                                                                 |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | Tags. Resources that have the tags specified by **tags** will be returned. If this parameter is not specified, all resources will be returned. |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | **Constraints**                                                                                                                                |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | -  Keys are in AND relationship, and values in a tag are in OR relationship.                                                                   |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | -  A maximum of 50 keys can be included. Each key can have a maximum of 10 values.                                                             |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | -  Each tag value can be an empty array but the structure cannot be missing.                                                                   |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | -  Each tag key and each value of the same tag key must be unique.                                                                             |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | **Range**                                                                                                                                      |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | N/A                                                                                                                                            |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | **Default Value**                                                                                                                              |
   |                 |                 |                                                                        |                                                                                                                                                |
   |                 |                 |                                                                        | N/A                                                                                                                                            |
   +-----------------+-----------------+------------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------+

.. _listfirewallsbytags__request_match:

.. table:: **Table 4** Match

   +-----------------+-----------------+-----------------+------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                                        |
   +=================+=================+=================+====================================================================================================================================+
   | key             | Yes             | String          | **Definition**                                                                                                                     |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | Tag key.                                                                                                                           |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | **Constraints**                                                                                                                    |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | Currently, the key can only be set to **resource_name**.                                                                           |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | **Range**                                                                                                                          |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | -  A tag key can contain a maximum of 128 Unicode characters and cannot be left blank.                                             |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | -  Each tag key of a resource must be unique.                                                                                      |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | -  A key can contain:                                                                                                              |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 |    -  Digits                                                                                                                       |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 |    -  Special characters: underscores (_), periods (.), colons (:), plus signs (+), hyphens (-), at signs (@), and equal signs (=) |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | - Letters                                                                                                                          |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | **Default Value**                                                                                                                  |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | N/A                                                                                                                                |
   +-----------------+-----------------+-----------------+------------------------------------------------------------------------------------------------------------------------------------+
   | value           | Yes             | String          | **Definition**                                                                                                                     |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | Tag value.                                                                                                                         |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | **Constraints**                                                                                                                    |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | N/A                                                                                                                                |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | **Range**                                                                                                                          |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | -  Each value can contain a maximum of 255 Unicode characters and can be left blank.                                               |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | -  A value can contain:                                                                                                            |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 |    -  Digits                                                                                                                       |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 |    -  Special characters: underscores (_), colons (:), plus signs (+), hyphens (-), at signs (@), and equal signs (=)              |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | - Letters                                                                                                                          |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | **Default Value**                                                                                                                  |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | N/A                                                                                                                                |
   +-----------------+-----------------+-----------------+------------------------------------------------------------------------------------------------------------------------------------+

.. _listfirewallsbytags__request_listtag:

.. table:: **Table 5** ListTag

   +-----------------+-----------------+------------------+------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type             | Description                                                                                                                        |
   +=================+=================+==================+====================================================================================================================================+
   | key             | Yes             | String           | **Definition**                                                                                                                     |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  | Tag key.                                                                                                                           |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  | **Constraints**                                                                                                                    |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  | N/A                                                                                                                                |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  | **Range**                                                                                                                          |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  | -  A tag key can contain a maximum of 128 Unicode characters and cannot be left blank.                                             |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  | -  Each tag key of a resource must be unique.                                                                                      |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  | -  A key can contain:                                                                                                              |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  |    -  Digits                                                                                                                       |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  |    -  Special characters: underscores (_), periods (.), colons (:), plus signs (+), hyphens (-), at signs (@), and equal signs (=) |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  | - Letters                                                                                                                          |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  | **Default Value**                                                                                                                  |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  | N/A                                                                                                                                |
   +-----------------+-----------------+------------------+------------------------------------------------------------------------------------------------------------------------------------+
   | values          | Yes             | Array of strings | **Definition**                                                                                                                     |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  | Tag values.                                                                                                                        |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  | **Constraints**                                                                                                                    |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  | The values are in the OR relationship.                                                                                             |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  | **Range**                                                                                                                          |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  | If **values** is left empty, it indicates any value.                                                                               |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  | **Default Value**                                                                                                                  |
   |                 |                 |                  |                                                                                                                                    |
   |                 |                 |                  | N/A                                                                                                                                |
   +-----------------+-----------------+------------------+------------------------------------------------------------------------------------------------------------------------------------+

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 6** Response body parameters

   +-----------------------+-------------------------------------------------------------------------------------------+-----------------------+
   | Parameter             | Type                                                                                      | Description           |
   +=======================+===========================================================================================+=======================+
   | resources             | Array of :ref:`ListResourceResp <listfirewallsbytags__response_listresourceresp>` objects | **Definition**        |
   |                       |                                                                                           |                       |
   |                       |                                                                                           | Resource list.        |
   |                       |                                                                                           |                       |
   |                       |                                                                                           | **Range**             |
   |                       |                                                                                           |                       |
   |                       |                                                                                           | N/A                   |
   +-----------------------+-------------------------------------------------------------------------------------------+-----------------------+
   | total_count           | Integer                                                                                   | **Definition**        |
   |                       |                                                                                           |                       |
   |                       |                                                                                           | Resource quantity.    |
   |                       |                                                                                           |                       |
   |                       |                                                                                           | **Range**             |
   |                       |                                                                                           |                       |
   |                       |                                                                                           | N/A                   |
   +-----------------------+-------------------------------------------------------------------------------------------+-----------------------+
   | request_id            | String                                                                                    | **Definition**        |
   |                       |                                                                                           |                       |
   |                       |                                                                                           | Request ID.           |
   |                       |                                                                                           |                       |
   |                       |                                                                                           | **Range**             |
   |                       |                                                                                           |                       |
   |                       |                                                                                           | N/A                   |
   +-----------------------+-------------------------------------------------------------------------------------------+-----------------------+

.. _listfirewallsbytags__response_listresourceresp:

.. table:: **Table 7** ListResourceResp

   +-----------------------+---------------------------------------------------------------------------------+-----------------------+
   | Parameter             | Type                                                                            | Description           |
   +=======================+=================================================================================+=======================+
   | resource_id           | String                                                                          | **Definition**        |
   |                       |                                                                                 |                       |
   |                       |                                                                                 | Resource ID.          |
   |                       |                                                                                 |                       |
   |                       |                                                                                 | **Range**             |
   |                       |                                                                                 |                       |
   |                       |                                                                                 | N/A                   |
   +-----------------------+---------------------------------------------------------------------------------+-----------------------+
   | resource_detail       | String                                                                          | **Definition**        |
   |                       |                                                                                 |                       |
   |                       |                                                                                 | Resource details.     |
   |                       |                                                                                 |                       |
   |                       |                                                                                 | **Range**             |
   |                       |                                                                                 |                       |
   |                       |                                                                                 | N/A                   |
   +-----------------------+---------------------------------------------------------------------------------+-----------------------+
   | resource_name         | String                                                                          | **Definition**        |
   |                       |                                                                                 |                       |
   |                       |                                                                                 | Resource name.        |
   |                       |                                                                                 |                       |
   |                       |                                                                                 | **Range**             |
   |                       |                                                                                 |                       |
   |                       |                                                                                 | N/A                   |
   +-----------------------+---------------------------------------------------------------------------------+-----------------------+
   | tags                  | Array of :ref:`ResourceTag <listfirewallsbytags__response_resourcetag>` objects | **Definition**        |
   |                       |                                                                                 |                       |
   |                       |                                                                                 | Tag list.             |
   |                       |                                                                                 |                       |
   |                       |                                                                                 | **Range**             |
   |                       |                                                                                 |                       |
   |                       |                                                                                 | N/A                   |
   +-----------------------+---------------------------------------------------------------------------------+-----------------------+

.. _listfirewallsbytags__response_resourcetag:

.. table:: **Table 8** ResourceTag

   +-----------------------+-----------------------+-----------------------+
   | Parameter             | Type                  | Description           |
   +=======================+=======================+=======================+
   | key                   | String                | **Definition**        |
   |                       |                       |                       |
   |                       |                       | Tag key.              |
   |                       |                       |                       |
   |                       |                       | **Range**             |
   |                       |                       |                       |
   |                       |                       | N/A                   |
   +-----------------------+-----------------------+-----------------------+
   | value                 | String                | **Definition**        |
   |                       |                       |                       |
   |                       |                       | Tag value.            |
   |                       |                       |                       |
   |                       |                       | **Range**             |
   |                       |                       |                       |
   |                       |                       | N/A                   |
   +-----------------------+-----------------------+-----------------------+

Example Requests
----------------

Query network ACLs using tags and matches. A maximum of 100 records can be returned. The query starts from the first record.

.. code-block::

   https://{Endpoint}/v3/{project_id}/firewalls/resource-instances/filter?limit=100&offset=0

   {
     "tags" : [ {
       "key" : "key1",
       "values" : [ "value1" ]
     } ],
     "matches" : [ {
       "key" : "resource_name",
       "value" : "network_aclv3_test"
     } ]
   }

Example Responses
-----------------

**Status code: 200**

.. code-block::

   {
     "resources" : [ {
       "resource_id" : "55046c0b-f38e-4bc4-988a-06529b34a7db",
       "resource_detail" : "",
       "resource_name" : "network_aclv3_test",
       "tags" : [ {
         "key" : "key1",
         "value" : "value1"
       }, {
         "key" : "key2",
         "value" : "value2"
       } ]
     }, {
       "resource_id" : "1828c600-793d-4570-987b-ac59f3ef0734",
       "resource_detail" : "",
       "resource_name" : "network_aclv3_test",
       "tags" : [ {
         "key" : "key1",
         "value" : "value1"
       }, {
         "key" : "key5",
         "value" : "value5"
       } ]
     } ],
     "request_id" : "2d9cef8c-4e17-40bc-9111-f3fc97b97294",
     "total_count" : 2
   }

Status Codes
------------

+-------------+-----------------------------------------------------------------------------------------+
| Status Code | Description                                                                             |
+=============+=========================================================================================+
| 200         | Normal request response. For more status codes, see :ref:`Status Codes <vpc_api_0002>`. |
+-------------+-----------------------------------------------------------------------------------------+

Error Codes
-----------

See :ref:`Error Codes <vpc_api_0003>`.
