:original_name: DeleteFirewallTag.html

.. _DeleteFirewallTag:

Deleting a Tag from a Network ACL
=================================

Function
--------

This API is used to delete a tag from a network ACL.

This API is idempotent. If the key to be deleted does not exist, error 404 is reported. The key cannot be empty or an empty string.

URI
---

DELETE /v3/{project_id}/firewalls/{firewall_id}/tags/{tag_key}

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
   | tag_key         | Yes             | String          | **Definition**                              |
   |                 |                 |                 |                                             |
   |                 |                 |                 | Tag key.                                    |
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

**Status code: 204**

None

Example Requests
----------------

Delete a tag from a network ACL.

.. code-block:: text

   DELETE https://{Endpoint}/v3/{project_id}/firewalls/{firewall_id}/tags/{tag_key}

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
