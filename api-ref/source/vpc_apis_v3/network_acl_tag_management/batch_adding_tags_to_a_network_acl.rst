:original_name: BatchCreateFirewallTags.html

.. _BatchCreateFirewallTags:

Batch Adding Tags to a Network ACL
==================================

Function
--------

This API is used to add tags to a network ACL in batches.

This API is idempotent. When you are creating tags with duplicate keys in the request body, an error is reported. During tag creation, duplicate keys are not allowed. If a key already exists in the database, its value will be overwritten.

URI
---

POST /v3/{project_id}/firewalls/{firewall_id}/tags/create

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

.. table:: **Table 2** Request body parameters

   +-----------------+-----------------+------------------------------------------------------------------------------------+----------------------------------------------------+
   | Parameter       | Mandatory       | Type                                                                               | Description                                        |
   +=================+=================+====================================================================================+====================================================+
   | tags            | Yes             | Array of :ref:`ResourceTag <batchcreatefirewalltags__request_resourcetag>` objects | **Definition**                                     |
   |                 |                 |                                                                                    |                                                    |
   |                 |                 |                                                                                    | Tag list.                                          |
   |                 |                 |                                                                                    |                                                    |
   |                 |                 |                                                                                    | **Constraints**                                    |
   |                 |                 |                                                                                    |                                                    |
   |                 |                 |                                                                                    | A maximum of 20 tag key-value pairs are supported. |
   |                 |                 |                                                                                    |                                                    |
   |                 |                 |                                                                                    | **Range**                                          |
   |                 |                 |                                                                                    |                                                    |
   |                 |                 |                                                                                    | N/A                                                |
   |                 |                 |                                                                                    |                                                    |
   |                 |                 |                                                                                    | **Default Value**                                  |
   |                 |                 |                                                                                    |                                                    |
   |                 |                 |                                                                                    | N/A                                                |
   +-----------------+-----------------+------------------------------------------------------------------------------------+----------------------------------------------------+

.. _batchcreatefirewalltags__request_resourcetag:

.. table:: **Table 3** ResourceTag

   +-----------------+-----------------+-----------------+------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                                        |
   +=================+=================+=================+====================================================================================================================================+
   | key             | Yes             | String          | **Definition**                                                                                                                     |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | Tag key.                                                                                                                           |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | **Constraints**                                                                                                                    |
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
   |                 |                 |                 | **Range**                                                                                                                          |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | N/A                                                                                                                                |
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
   |                 |                 |                 | **Range**                                                                                                                          |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | N/A                                                                                                                                |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | **Default Value**                                                                                                                  |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | N/A                                                                                                                                |
   +-----------------+-----------------+-----------------+------------------------------------------------------------------------------------------------------------------------------------+

Response Parameters
-------------------

**Status code: 204**

None

Example Requests
----------------

Add two tags to a network ACL. For one tag, the key is **keyxxx** and the value is **value1**. The key of the other tag is **keyyyy**, and the value is **value2**.

.. code-block:: text

   POST https://{Endpoint}/v3/{project_id}/firewalls/{firewall_id}/tags/create

   {
     "tags" : [ {
       "key" : "keyxxx",
       "value" : "value1"
     }, {
       "key" : "keyyyy",
       "value" : "value2"
     } ]
   }

Example Responses
-----------------

None

Status Codes
------------

+-------------+-----------------------------------------------------------------------------------------+
| Status Code | Description                                                                             |
+=============+=========================================================================================+
| 204         | Normal request response. For more status codes, see :ref:`Status Codes <vpc_api_0002>`. |
+-------------+-----------------------------------------------------------------------------------------+

Error Codes
-----------

See :ref:`Error Codes <vpc_api_0003>`.
