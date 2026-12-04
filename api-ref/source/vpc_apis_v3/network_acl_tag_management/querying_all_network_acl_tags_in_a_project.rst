:original_name: ListFirewallTags.html

.. _ListFirewallTags:

Querying All Network ACL Tags in a Project
==========================================

Function
--------

This API is used to query all tags of network ACLs in a project.

URI
---

GET /v3/{project_id}/firewalls/tags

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

None

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 3** Response body parameters

   +-----------------------+----------------------------------------------------------------------+-----------------------+
   | Parameter             | Type                                                                 | Description           |
   +=======================+======================================================================+=======================+
   | tags                  | Array of :ref:`ListTag <listfirewalltags__response_listtag>` objects | **Definition**        |
   |                       |                                                                      |                       |
   |                       |                                                                      | Tag list.             |
   |                       |                                                                      |                       |
   |                       |                                                                      | **Range**             |
   |                       |                                                                      |                       |
   |                       |                                                                      | N/A                   |
   +-----------------------+----------------------------------------------------------------------+-----------------------+
   | request_id            | String                                                               | **Definition**        |
   |                       |                                                                      |                       |
   |                       |                                                                      | Request ID.           |
   |                       |                                                                      |                       |
   |                       |                                                                      | **Range**             |
   |                       |                                                                      |                       |
   |                       |                                                                      | N/A                   |
   +-----------------------+----------------------------------------------------------------------+-----------------------+
   | total_count           | Integer                                                              | **Definition**        |
   |                       |                                                                      |                       |
   |                       |                                                                      | Resource quantity.    |
   |                       |                                                                      |                       |
   |                       |                                                                      | **Range**             |
   |                       |                                                                      |                       |
   |                       |                                                                      | N/A                   |
   +-----------------------+----------------------------------------------------------------------+-----------------------+

.. _listfirewalltags__response_listtag:

.. table:: **Table 4** ListTag

   +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter             | Type                  | Description                                                                                                                        |
   +=======================+=======================+====================================================================================================================================+
   | key                   | String                | **Definition**                                                                                                                     |
   |                       |                       |                                                                                                                                    |
   |                       |                       | Tag key.                                                                                                                           |
   |                       |                       |                                                                                                                                    |
   |                       |                       | **Range**                                                                                                                          |
   |                       |                       |                                                                                                                                    |
   |                       |                       | -  A tag key can contain a maximum of 128 Unicode characters and cannot be left blank.                                             |
   |                       |                       |                                                                                                                                    |
   |                       |                       | -  Each tag key of a resource must be unique.                                                                                      |
   |                       |                       |                                                                                                                                    |
   |                       |                       | -  A key can contain:                                                                                                              |
   |                       |                       |                                                                                                                                    |
   |                       |                       |    -  Digits                                                                                                                       |
   |                       |                       |                                                                                                                                    |
   |                       |                       |    -  Special characters: underscores (_), periods (.), colons (:), plus signs (+), hyphens (-), at signs (@), and equal signs (=) |
   |                       |                       |                                                                                                                                    |
   |                       |                       | - Letters                                                                                                                          |
   +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------------------------------+
   | values                | Array of strings      | **Definition**                                                                                                                     |
   |                       |                       |                                                                                                                                    |
   |                       |                       | Tag values.                                                                                                                        |
   |                       |                       |                                                                                                                                    |
   |                       |                       | **Range**                                                                                                                          |
   |                       |                       |                                                                                                                                    |
   |                       |                       | If **values** is left empty, it indicates any value.                                                                               |
   +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------------------------------+

Example Requests
----------------

Query tags of network ACLs by project ID.

.. code-block:: text

   GET https://{Endpoint}/v3/{project_id}/firewalls/tags

Example Responses
-----------------

**Status code: 200**

.. code-block::

   {
     "request_id" : "65ae533b-f32c-49df-9b5d-e55eda8f2c25",
     "tags" : [ {
       "key" : "key1",
       "values" : [ "value1", "value2" ]
     }, {
       "key" : "key2",
       "values" : [ "value2" ]
     }, {
       "key" : "key3",
       "values" : [ "value3" ]
     }, {
       "key" : "key4",
       "values" : [ "value4" ]
     }, {
       "key" : "key5",
       "values" : [ "value5" ]
     }, {
       "key" : "keyyyy",
       "values" : [ "value2" ]
     } ],
     "total_count" : 6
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
