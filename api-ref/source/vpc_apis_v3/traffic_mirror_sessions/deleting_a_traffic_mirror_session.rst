:original_name: DeleteTrafficMirrorSession.html

.. _DeleteTrafficMirrorSession:

Deleting a Traffic Mirror Session
=================================

Function
--------

This API is used to delete a traffic mirror session.

URI
---

DELETE /v3/{project_id}/vpc/traffic-mirror-sessions/{traffic_mirror_session_id}

.. table:: **Table 1** Path Parameters

   +---------------------------+-----------------+-----------------+-------------------------------------------------------------+
   | Parameter                 | Mandatory       | Type            | Description                                                 |
   +===========================+=================+=================+=============================================================+
   | project_id                | Yes             | String          | **Definition**                                              |
   |                           |                 |                 |                                                             |
   |                           |                 |                 | ID of the project that a traffic mirror session belongs to. |
   |                           |                 |                 |                                                             |
   |                           |                 |                 | **Constraints**                                             |
   |                           |                 |                 |                                                             |
   |                           |                 |                 | N/A                                                         |
   |                           |                 |                 |                                                             |
   |                           |                 |                 | **Range**                                                   |
   |                           |                 |                 |                                                             |
   |                           |                 |                 | N/A                                                         |
   |                           |                 |                 |                                                             |
   |                           |                 |                 | **Default Value**                                           |
   |                           |                 |                 |                                                             |
   |                           |                 |                 | N/A                                                         |
   +---------------------------+-----------------+-----------------+-------------------------------------------------------------+
   | traffic_mirror_session_id | Yes             | String          | **Definition**                                              |
   |                           |                 |                 |                                                             |
   |                           |                 |                 | Traffic mirror session ID.                                  |
   |                           |                 |                 |                                                             |
   |                           |                 |                 | **Constraints**                                             |
   |                           |                 |                 |                                                             |
   |                           |                 |                 | N/A                                                         |
   |                           |                 |                 |                                                             |
   |                           |                 |                 | **Range**                                                   |
   |                           |                 |                 |                                                             |
   |                           |                 |                 | N/A                                                         |
   |                           |                 |                 |                                                             |
   |                           |                 |                 | **Default Value**                                           |
   |                           |                 |                 |                                                             |
   |                           |                 |                 | N/A                                                         |
   +---------------------------+-----------------+-----------------+-------------------------------------------------------------+

Request Parameters
------------------

None

Response Parameters
-------------------

**Status code: 204**

None

Example Requests
----------------

Deleting a traffic mirror session

.. code-block:: text

   DELETE http://{endpoint}/v3/{project_id}/vpc/traffic-mirror-sessions/16538eda-7e94-4b90-b5f3-a653f62dc817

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
