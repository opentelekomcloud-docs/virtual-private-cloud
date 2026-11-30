:original_name: CountFirewallsByTags.html

.. _CountFirewallsByTags:

Querying the Number of Network ACLs by Tag
==========================================

Function
--------

This API is used to query the number of network ACLs by tag.

URI
---

POST /v3/{project_id}/firewalls/resource-instances/count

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

Request Parameters
------------------

.. table:: **Table 2** Request body parameters

   +-----------------+-----------------+-------------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type                                                                    | Description                                                                                                                                    |
   +=================+=================+=========================================================================+================================================================================================================================================+
   | matches         | No              | Array of :ref:`Match <countfirewallsbytags__request_match>` objects     | **Definition**                                                                                                                                 |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | Search criteria. This parameter specifies the key-value pair to be matched in the query.                                                       |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | **Constraints**                                                                                                                                |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | -  The key is a dictionary value, and the value range is fixed.                                                                                |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | -  Duplicate keys or unsupported keys are not allowed.                                                                                         |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | -  Currently, the key can only be set to **resource_name**.                                                                                    |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | **Range**                                                                                                                                      |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | N/A                                                                                                                                            |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | **Default Value**                                                                                                                              |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | N/A                                                                                                                                            |
   +-----------------+-----------------+-------------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------+
   | tags            | No              | Array of :ref:`ListTag <countfirewallsbytags__request_listtag>` objects | **Definition**                                                                                                                                 |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | Tags. Resources that have the tags specified by **tags** will be returned. If this parameter is not specified, all resources will be returned. |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | **Constraints**                                                                                                                                |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | -  Keys are in AND relationship, and values in a tag are in OR relationship.                                                                   |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | -  A maximum of 50 keys can be included. Each key can have a maximum of 10 values.                                                             |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | -  Each tag value can be an empty array but the structure cannot be missing.                                                                   |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | -  Each tag key and each value of the same tag key must be unique.                                                                             |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | **Range**                                                                                                                                      |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | N/A                                                                                                                                            |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | **Default Value**                                                                                                                              |
   |                 |                 |                                                                         |                                                                                                                                                |
   |                 |                 |                                                                         | N/A                                                                                                                                            |
   +-----------------+-----------------+-------------------------------------------------------------------------+------------------------------------------------------------------------------------------------------------------------------------------------+

.. _countfirewallsbytags__request_match:

.. table:: **Table 3** Match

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

.. _countfirewallsbytags__request_listtag:

.. table:: **Table 4** ListTag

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

.. table:: **Table 5** Response body parameters

   +-----------------------+-----------------------+-----------------------+
   | Parameter             | Type                  | Description           |
   +=======================+=======================+=======================+
   | request_id            | String                | **Definition**        |
   |                       |                       |                       |
   |                       |                       | Request ID.           |
   |                       |                       |                       |
   |                       |                       | **Range**             |
   |                       |                       |                       |
   |                       |                       | N/A                   |
   +-----------------------+-----------------------+-----------------------+
   | total_count           | Integer               | **Definition**        |
   |                       |                       |                       |
   |                       |                       | Resource quantity.    |
   |                       |                       |                       |
   |                       |                       | **Range**             |
   |                       |                       |                       |
   |                       |                       | N/A                   |
   +-----------------------+-----------------------+-----------------------+

Example Requests
----------------

Query network ACLs using tags and matches.

.. code-block:: text

   POST https://{Endpoint}/v3/{project_id}/firewalls/resource-instances/count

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
     "request_id" : "239df34e-a651-4631-aaa1-d5fef231933a",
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
