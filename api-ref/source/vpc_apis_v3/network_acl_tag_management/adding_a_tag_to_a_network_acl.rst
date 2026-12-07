:original_name: CreateFirewallTag.html

.. _CreateFirewallTag:

Adding a Tag to a Network ACL
=============================

Function
--------

This API is used to add a tag to a network ACL. Tags help you identify, categorize, and search for cloud resources easier.

This API is idempotent. If a to-be-created tag has the same key as an existing tag, the tag will be created and overwrite the existing one.

URI
---

POST /v3/{project_id}/firewalls/{firewall_id}/tags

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

   +-----------------+-----------------+--------------------------------------------------------------------+------------------------------------------------+
   | Parameter       | Mandatory       | Type                                                               | Description                                    |
   +=================+=================+====================================================================+================================================+
   | tag             | Yes             | :ref:`ResourceTag <createfirewalltag__request_resourcetag>` object | **Definition**                                 |
   |                 |                 |                                                                    |                                                |
   |                 |                 |                                                                    | Request body for adding tags to a network ACL. |
   |                 |                 |                                                                    |                                                |
   |                 |                 |                                                                    | **Constraints**                                |
   |                 |                 |                                                                    |                                                |
   |                 |                 |                                                                    | N/A                                            |
   |                 |                 |                                                                    |                                                |
   |                 |                 |                                                                    | **Range**                                      |
   |                 |                 |                                                                    |                                                |
   |                 |                 |                                                                    | N/A                                            |
   |                 |                 |                                                                    |                                                |
   |                 |                 |                                                                    | **Default Value**                              |
   |                 |                 |                                                                    |                                                |
   |                 |                 |                                                                    | N/A                                            |
   +-----------------+-----------------+--------------------------------------------------------------------+------------------------------------------------+

.. _createfirewalltag__request_resourcetag:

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

Add a tag to a network ACL. Set the tag key to **key4** and tag value to **value4**.

.. code-block:: text

   POST https://{Endpoint}/v3/{project_id}/firewalls/{firewall_id}/tags

   {
     "tag" : {
       "key" : "key4",
       "value" : "value4"
     }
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
