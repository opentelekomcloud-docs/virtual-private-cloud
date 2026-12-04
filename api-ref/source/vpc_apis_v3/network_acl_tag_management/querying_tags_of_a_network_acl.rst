:original_name: ShowFirewallTags.html

.. _ShowFirewallTags:

Querying Tags of a Network ACL
==============================

Function
--------

This API is used to query tags of a specific network ACL.

URI
---

GET /v3/{project_id}/firewalls/{firewall_id}/tags

.. table:: **Table 1** Path Parameters

   +-----------------+-----------------+-----------------+---------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                 |
   +=================+=================+=================+=============================================+
   | firewall_id     | Yes             | String          | **Definition**                              |
   |                 |                 |                 |                                             |
   |                 |                 |                 | ID of a network ACL.                        |
   |                 |                 |                 |                                             |
   |                 |                 |                 | **Constraints**                             |
   |                 |                 |                 |                                             |
   |                 |                 |                 | The network ACL with a given ID must exist. |
   |                 |                 |                 |                                             |
   |                 |                 |                 | **Range**                                   |
   |                 |                 |                 |                                             |
   |                 |                 |                 | The value must be a valid UUID.             |
   |                 |                 |                 |                                             |
   |                 |                 |                 | **Default Value**                           |
   |                 |                 |                 |                                             |
   |                 |                 |                 | N/A                                         |
   +-----------------+-----------------+-----------------+---------------------------------------------+
   | project_id      | Yes             | String          | **Definition**                              |
   |                 |                 |                 |                                             |
   |                 |                 |                 | Project ID.                                 |
   |                 |                 |                 |                                             |
   |                 |                 |                 | **Constraints**                             |
   |                 |                 |                 |                                             |
   |                 |                 |                 | N/A                                         |
   |                 |                 |                 |                                             |
   |                 |                 |                 | **Range**                                   |
   |                 |                 |                 |                                             |
   |                 |                 |                 | N/A                                         |
   |                 |                 |                 |                                             |
   |                 |                 |                 | **Default Value**                           |
   |                 |                 |                 |                                             |
   |                 |                 |                 | N/A                                         |
   +-----------------+-----------------+-----------------+---------------------------------------------+

Request Parameters
------------------

None

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 2** Response body parameters

   +-----------------------+------------------------------------------------------------------------------+-----------------------+
   | Parameter             | Type                                                                         | Description           |
   +=======================+==============================================================================+=======================+
   | tags                  | Array of :ref:`ResourceTag <showfirewalltags__response_resourcetag>` objects | **Definition**        |
   |                       |                                                                              |                       |
   |                       |                                                                              | Tags.                 |
   |                       |                                                                              |                       |
   |                       |                                                                              | **Range**             |
   |                       |                                                                              |                       |
   |                       |                                                                              | N/A                   |
   +-----------------------+------------------------------------------------------------------------------+-----------------------+
   | request_id            | String                                                                       | **Definition**        |
   |                       |                                                                              |                       |
   |                       |                                                                              | Request ID.           |
   |                       |                                                                              |                       |
   |                       |                                                                              | **Range**             |
   |                       |                                                                              |                       |
   |                       |                                                                              | N/A                   |
   +-----------------------+------------------------------------------------------------------------------+-----------------------+

.. _showfirewalltags__response_resourcetag:

.. table:: **Table 3** ResourceTag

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

Query tags of a network ACL.

.. code-block:: text

   GET https://{Endpoint}/v3/{project_id}/firewalls/{firewall_id}/tags

Example Responses
-----------------

**Status code: 200**

.. code-block::

   {
     "request_id" : "95cedc2b-4b3d-4e5c-af29-74576daf5513",
     "tags" : [ {
       "key" : "key5",
       "value" : "value5"
     }, {
       "key" : "key1",
       "value" : "value1"
     } ]
   }

Status Codes
------------

+-------------+-------------------------------------------------------------------------------------------------+
| Status Code | Description                                                                                     |
+=============+=================================================================================================+
| 200         | The GET operation is successful. For more status codes, see :ref:`Status Codes <vpc_api_0002>`. |
+-------------+-------------------------------------------------------------------------------------------------+

Error Codes
-----------

See :ref:`Error Codes <vpc_api_0003>`.
