:original_name: DeleteTrafficMirrorFilterRule.html

.. _DeleteTrafficMirrorFilterRule:

Deleting a Traffic Mirror Filter Rule
=====================================

Function
--------

This API is used to delete the inbound and outbound rules of a mirror filter.

URI
---

DELETE /v3/{project_id}/vpc/traffic-mirror-filter-rules/{traffic_mirror_filter_rule_id}

.. table:: **Table 1** Path Parameters

   +-------------------------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter                     | Mandatory       | Type            | Description                                                                                                                                                                                                                                                    |
   +===============================+=================+=================+================================================================================================================================================================================================================================================================+
   | project_id                    | Yes             | String          | **Definition**                                                                                                                                                                                                                                                 |
   |                               |                 |                 |                                                                                                                                                                                                                                                                |
   |                               |                 |                 | ID of the project that a traffic mirror filter rule belongs to.                                                                                                                                                                                                |
   |                               |                 |                 |                                                                                                                                                                                                                                                                |
   |                               |                 |                 | **Constraints**                                                                                                                                                                                                                                                |
   |                               |                 |                 |                                                                                                                                                                                                                                                                |
   |                               |                 |                 | N/A                                                                                                                                                                                                                                                            |
   |                               |                 |                 |                                                                                                                                                                                                                                                                |
   |                               |                 |                 | **Range**                                                                                                                                                                                                                                                      |
   |                               |                 |                 |                                                                                                                                                                                                                                                                |
   |                               |                 |                 | N/A                                                                                                                                                                                                                                                            |
   |                               |                 |                 |                                                                                                                                                                                                                                                                |
   |                               |                 |                 | **Default Value**                                                                                                                                                                                                                                              |
   |                               |                 |                 |                                                                                                                                                                                                                                                                |
   |                               |                 |                 | N/A                                                                                                                                                                                                                                                            |
   +-------------------------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | traffic_mirror_filter_rule_id | Yes             | String          | **Definition**                                                                                                                                                                                                                                                 |
   |                               |                 |                 |                                                                                                                                                                                                                                                                |
   |                               |                 |                 | ID of a traffic mirror filter rule. You can call the API :ref:`Querying Traffic Mirror Filter Rules <listtrafficmirrorfilterrules>` to obtain the ID of the target traffic mirror filter rule, and then use this API to delete the traffic mirror filter rule. |
   |                               |                 |                 |                                                                                                                                                                                                                                                                |
   |                               |                 |                 | **Constraints**                                                                                                                                                                                                                                                |
   |                               |                 |                 |                                                                                                                                                                                                                                                                |
   |                               |                 |                 | N/A                                                                                                                                                                                                                                                            |
   |                               |                 |                 |                                                                                                                                                                                                                                                                |
   |                               |                 |                 | **Range**                                                                                                                                                                                                                                                      |
   |                               |                 |                 |                                                                                                                                                                                                                                                                |
   |                               |                 |                 | N/A                                                                                                                                                                                                                                                            |
   |                               |                 |                 |                                                                                                                                                                                                                                                                |
   |                               |                 |                 | **Default Value**                                                                                                                                                                                                                                              |
   |                               |                 |                 |                                                                                                                                                                                                                                                                |
   |                               |                 |                 | N/A                                                                                                                                                                                                                                                            |
   +-------------------------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Request Parameters
------------------

None

Response Parameters
-------------------

**Status code: 204**

None

Example Requests
----------------

Deleting a traffic mirror filter rule

.. code-block:: text

   DELETE http://{endpoint}/v3/{project_id}/vpc/traffic-mirror-filter-rules/2230d5a2-1868-4264-b917-0e06fa132898

Example Responses
-----------------

None

Status Codes
------------

=========== ===========
Status Code Description
=========== ===========
204         No Content
=========== ===========

Error Codes
-----------

See :ref:`Error Codes <vpc_api_0003>`.
