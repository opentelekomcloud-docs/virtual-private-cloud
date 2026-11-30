:original_name: BatchDeleteFirewallTags.html

.. _BatchDeleteFirewallTags:

Batch Deleting Tags from a Network ACL
======================================

Function
--------

This API is used to delete tags from a network ACL in batches.

This API is idempotent. If the deleted tag does not exist, the deletion is considered successful by default. The tag character set range is not verified during tag deletion. When you delete tags, the tag structure cannot be missing, and the key cannot be left blank or be an empty string.

URI
---

POST /v3/{project_id}/firewalls/{firewall_id}/tags/delete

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

   +-----------------+-----------------+----------------------------------------------------------------------------------------------------------------------+---------------------------------------------------+
   | Parameter       | Mandatory       | Type                                                                                                                 | Description                                       |
   +=================+=================+======================================================================================================================+===================================================+
   | tags            | Yes             | Array of :ref:`DeleteResourceTagRequestBody <batchdeletefirewalltags__request_deleteresourcetagrequestbody>` objects | **Definition**                                    |
   |                 |                 |                                                                                                                      |                                                   |
   |                 |                 |                                                                                                                      | Tags to be deleted.                               |
   |                 |                 |                                                                                                                      |                                                   |
   |                 |                 |                                                                                                                      | **Constraints**                                   |
   |                 |                 |                                                                                                                      |                                                   |
   |                 |                 |                                                                                                                      | A maximum of 20 tag key-value pairs is supported. |
   |                 |                 |                                                                                                                      |                                                   |
   |                 |                 |                                                                                                                      | **Range**                                         |
   |                 |                 |                                                                                                                      |                                                   |
   |                 |                 |                                                                                                                      | N/A                                               |
   |                 |                 |                                                                                                                      |                                                   |
   |                 |                 |                                                                                                                      | **Default Value**                                 |
   |                 |                 |                                                                                                                      |                                                   |
   |                 |                 |                                                                                                                      | N/A                                               |
   +-----------------+-----------------+----------------------------------------------------------------------------------------------------------------------+---------------------------------------------------+

.. _batchdeletefirewalltags__request_deleteresourcetagrequestbody:

.. table:: **Table 3** DeleteResourceTagRequestBody

   +-----------------+-----------------+-----------------+------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                                        |
   +=================+=================+=================+====================================================================================================================================+
   | key             | Yes             | String          | **Definition**                                                                                                                     |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | Tag key.                                                                                                                           |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | **Constraints**                                                                                                                    |
   |                 |                 |                 |                                                                                                                                    |
   |                 |                 |                 | N/A                                                                                                                                |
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
   | value           | No              | String          | **Definition**                                                                                                                     |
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

Response Parameters
-------------------

**Status code: 204**

None

Example Requests
----------------

Delete tags from a network ACL in batches. The key of the tag is **keyxxx**, and the value is **value1**.

.. code-block:: text

   POST https://{Endpoint}/v3/{project_id}/firewalls/{firewall_id}/tags/delete

   {
     "tags" : [ {
       "key" : "keyxxx",
       "value" : "value1"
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
