:original_name: DeleteTrafficMirrorFilter.html

.. _DeleteTrafficMirrorFilter:

Deleting a Traffic Mirror Filter
================================

Function
--------

This API is used to delete a mirror filter if it is no longer needed. If a mirror filter has mirror sessions associated, disassociate the mirror sessions first and then delete the mirror filter.

URI
---

DELETE /v3/{project_id}/vpc/traffic-mirror-filters/{traffic_mirror_filter_id}

.. table:: **Table 1** Path Parameters

   +--------------------------+-----------------+-----------------+------------------------------------------------------------+
   | Parameter                | Mandatory       | Type            | Description                                                |
   +==========================+=================+=================+============================================================+
   | project_id               | Yes             | String          | **Definition**                                             |
   |                          |                 |                 |                                                            |
   |                          |                 |                 | ID of the project that a traffic mirror filter belongs to. |
   |                          |                 |                 |                                                            |
   |                          |                 |                 | **Constraints**                                            |
   |                          |                 |                 |                                                            |
   |                          |                 |                 | N/A                                                        |
   |                          |                 |                 |                                                            |
   |                          |                 |                 | **Range**                                                  |
   |                          |                 |                 |                                                            |
   |                          |                 |                 | N/A                                                        |
   |                          |                 |                 |                                                            |
   |                          |                 |                 | **Default Value**                                          |
   |                          |                 |                 |                                                            |
   |                          |                 |                 | N/A                                                        |
   +--------------------------+-----------------+-----------------+------------------------------------------------------------+
   | traffic_mirror_filter_id | Yes             | String          | **Definition**                                             |
   |                          |                 |                 |                                                            |
   |                          |                 |                 | Traffic mirror filter ID.                                  |
   |                          |                 |                 |                                                            |
   |                          |                 |                 | **Constraints**                                            |
   |                          |                 |                 |                                                            |
   |                          |                 |                 | N/A                                                        |
   |                          |                 |                 |                                                            |
   |                          |                 |                 | **Range**                                                  |
   |                          |                 |                 |                                                            |
   |                          |                 |                 | N/A                                                        |
   |                          |                 |                 |                                                            |
   |                          |                 |                 | **Default Value**                                          |
   |                          |                 |                 |                                                            |
   |                          |                 |                 | N/A                                                        |
   +--------------------------+-----------------+-----------------+------------------------------------------------------------+

Request Parameters
------------------

None

Response Parameters
-------------------

**Status code: 204**

None

Example Requests
----------------

Deleting a traffic mirror filter

.. code-block:: text

   DELETE http://{endpoint}/v3/{project_id}/vpc/traffic-mirror-filters/59d2b2e7-0d35-41f7-a12e-f7699366cd21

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
