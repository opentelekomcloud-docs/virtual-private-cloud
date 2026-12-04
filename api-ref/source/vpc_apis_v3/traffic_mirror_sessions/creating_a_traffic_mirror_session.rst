:original_name: CreateTrafficMirrorSession.html

.. _CreateTrafficMirrorSession:

Creating a Traffic Mirror Session
=================================

Function
--------

This API is used to create a mirror session. A mirror session can be associated with a mirror filter, multiple mirror sources, and a mirror target. A mirror session mirrors traffic from a mirror source to a mirror target that meets the mirror filter.

URI
---

POST /v3/{project_id}/vpc/traffic-mirror-sessions

.. table:: **Table 1** Path Parameters

   +-----------------+-----------------+-----------------+-------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                 |
   +=================+=================+=================+=============================================================+
   | project_id      | Yes             | String          | **Definition**                                              |
   |                 |                 |                 |                                                             |
   |                 |                 |                 | ID of the project that a traffic mirror session belongs to. |
   |                 |                 |                 |                                                             |
   |                 |                 |                 | **Constraints**                                             |
   |                 |                 |                 |                                                             |
   |                 |                 |                 | N/A                                                         |
   |                 |                 |                 |                                                             |
   |                 |                 |                 | **Range**                                                   |
   |                 |                 |                 |                                                             |
   |                 |                 |                 | N/A                                                         |
   |                 |                 |                 |                                                             |
   |                 |                 |                 | **Default Value**                                           |
   |                 |                 |                 |                                                             |
   |                 |                 |                 | N/A                                                         |
   +-----------------+-----------------+-----------------+-------------------------------------------------------------+

Request Parameters
------------------

.. table:: **Table 2** Request body parameters

   +------------------------+-----------------+-----------------------------------------------------------------------------------------------------------------------+-------------------------+
   | Parameter              | Mandatory       | Type                                                                                                                  | Description             |
   +========================+=================+=======================================================================================================================+=========================+
   | traffic_mirror_session | Yes             | :ref:`CreateTrafficMirrorSessionOption <createtrafficmirrorsession__request_createtrafficmirrorsessionoption>` object | **Definition**          |
   |                        |                 |                                                                                                                       |                         |
   |                        |                 |                                                                                                                       | Traffic mirror session. |
   |                        |                 |                                                                                                                       |                         |
   |                        |                 |                                                                                                                       | **Constraints**         |
   |                        |                 |                                                                                                                       |                         |
   |                        |                 |                                                                                                                       | N/A                     |
   |                        |                 |                                                                                                                       |                         |
   |                        |                 |                                                                                                                       | **Range**               |
   |                        |                 |                                                                                                                       |                         |
   |                        |                 |                                                                                                                       | N/A                     |
   |                        |                 |                                                                                                                       |                         |
   |                        |                 |                                                                                                                       | **Default Value**       |
   |                        |                 |                                                                                                                       |                         |
   |                        |                 |                                                                                                                       | N/A                     |
   +------------------------+-----------------+-----------------------------------------------------------------------------------------------------------------------+-------------------------+

.. _createtrafficmirrorsession__request_createtrafficmirrorsessionoption:

.. table:: **Table 3** CreateTrafficMirrorSessionOption

   +----------------------------+-----------------+------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter                  | Mandatory       | Type             | Description                                                                                                                                                      |
   +============================+=================+==================+==================================================================================================================================================================+
   | name                       | Yes             | String           | **Definition**                                                                                                                                                   |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | Name of a traffic mirror session.                                                                                                                                |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Constraints**                                                                                                                                                  |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | The value can contain 1 to 64 characters, including letters, digits, underscores (_), hyphens (-), and periods (.).                                              |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Range**                                                                                                                                                        |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | N/A                                                                                                                                                              |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Default Value**                                                                                                                                                |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | N/A                                                                                                                                                              |
   +----------------------------+-----------------+------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | description                | No              | String           | **Definition**                                                                                                                                                   |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | Description of a traffic mirror session.                                                                                                                         |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Constraints**                                                                                                                                                  |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | The value can contain 0 to 255 characters and cannot contain angle brackets (< or >).                                                                            |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Range**                                                                                                                                                        |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | N/A                                                                                                                                                              |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Default Value**                                                                                                                                                |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | N/A                                                                                                                                                              |
   +----------------------------+-----------------+------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | traffic_mirror_filter_id   | Yes             | String           | **Definition**                                                                                                                                                   |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | Traffic mirror filter ID.                                                                                                                                        |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Constraints**                                                                                                                                                  |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | None                                                                                                                                                             |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Range**                                                                                                                                                        |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | None                                                                                                                                                             |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Default Value**                                                                                                                                                |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | None                                                                                                                                                             |
   +----------------------------+-----------------+------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | traffic_mirror_sources     | No              | Array of strings | **Definition**                                                                                                                                                   |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | IDs of the mirror sources. IDs of network interfaces attached to an ECS can be used as mirror source IDs.                                                        |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Constraints**                                                                                                                                                  |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | -  Each traffic mirror session can have up to 10 mirror sources by default.                                                                                      |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | -  **traffic_mirror_source_ids** and **traffic_mirror_sources** cannot be both specified in a request.                                                           |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Range**                                                                                                                                                        |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | N/A                                                                                                                                                              |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Default Value**                                                                                                                                                |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | N/A                                                                                                                                                              |
   +----------------------------+-----------------+------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | traffic_mirror_target_id   | Yes             | String           | **Definition**                                                                                                                                                   |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | ID of the mirror target. IDs of network interfaces and load balancers attached to an ECS can be used as mirror target IDs.                                       |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Constraints**                                                                                                                                                  |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | N/A                                                                                                                                                              |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Range**                                                                                                                                                        |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | N/A                                                                                                                                                              |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Default Value**                                                                                                                                                |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | N/A                                                                                                                                                              |
   +----------------------------+-----------------+------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | traffic_mirror_target_type | Yes             | String           | **Definition**                                                                                                                                                   |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | Mirror target type.                                                                                                                                              |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Constraints**                                                                                                                                                  |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | N/A                                                                                                                                                              |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Range**                                                                                                                                                        |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | -  **eni**: elastic network interface                                                                                                                            |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | -  **elb**: private network load balancer                                                                                                                        |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Default Value**                                                                                                                                                |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | N/A                                                                                                                                                              |
   +----------------------------+-----------------+------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | virtual_network_id         | No              | String           | **Definition**                                                                                                                                                   |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | VXLAN network identifier (VNI).                                                                                                                                  |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | A mirror target can be associated with multiple mirror sessions. The VNI is used to distinguish different mirror sessions for the mirror target.                 |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Constraints**                                                                                                                                                  |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | N/A                                                                                                                                                              |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Range**                                                                                                                                                        |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | 0 to 16777215                                                                                                                                                    |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Default Value**                                                                                                                                                |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **1**                                                                                                                                                            |
   +----------------------------+-----------------+------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | packet_length              | No              | String           | **Definition**                                                                                                                                                   |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | The number of bytes that meet the mirror filter and will be mirrored.                                                                                            |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Constraints**                                                                                                                                                  |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | N/A                                                                                                                                                              |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Range**                                                                                                                                                        |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | 1 to 1460 bytes                                                                                                                                                  |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Default Value**                                                                                                                                                |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | 96 bytes                                                                                                                                                         |
   +----------------------------+-----------------+------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | priority                   | Yes             | Integer          | **Definition**                                                                                                                                                   |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | Priority of a mirror session.                                                                                                                                    |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Constraints**                                                                                                                                                  |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | -  Priorities must be unique for each mirror session of the same account in a region.                                                                            |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | -  A mirror source can be associated with multiple mirror sessions at the same time. The mirror sessions are matched from the lowest value to the highest value. |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Range**                                                                                                                                                        |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | The value ranges from 1 to 32766. A smaller value indicates a higher priority.                                                                                   |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Default Value**                                                                                                                                                |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | N/A                                                                                                                                                              |
   +----------------------------+-----------------+------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | enabled                    | No              | String           | **Definition**                                                                                                                                                   |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | Whether the traffic mirror session is enabled. This field can be used to filter traffic mirror sessions.                                                         |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Constraints**                                                                                                                                                  |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | Filtering by multiple values is not supported.                                                                                                                   |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Range**                                                                                                                                                        |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | -  **true**: Filter traffic mirror sessions that are enabled.                                                                                                    |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | -  **false**: Filter traffic mirror sessions that are disabled.                                                                                                  |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Default Value**                                                                                                                                                |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **false**                                                                                                                                                        |
   +----------------------------+-----------------+------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | type                       | No              | String           | **Definition**                                                                                                                                                   |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | Supported mirror source type.                                                                                                                                    |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Constraints**                                                                                                                                                  |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | N/A                                                                                                                                                              |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Range**                                                                                                                                                        |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | -  **eni**: network interface                                                                                                                                    |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | -  **eip**: EIP                                                                                                                                                  |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | **Default Value**                                                                                                                                                |
   |                            |                 |                  |                                                                                                                                                                  |
   |                            |                 |                  | N/A                                                                                                                                                              |
   +----------------------------+-----------------+------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Response Parameters
-------------------

**Status code: 201**

.. table:: **Table 4** Response body parameters

   +------------------------+------------------------------------------------------------------------------------------------+--------------------------------------------------------------------+
   | Parameter              | Type                                                                                           | Description                                                        |
   +========================+================================================================================================+====================================================================+
   | traffic_mirror_session | :ref:`TrafficMirrorSession <createtrafficmirrorsession__response_trafficmirrorsession>` object | **Definition**:                                                    |
   |                        |                                                                                                |                                                                    |
   |                        |                                                                                                | Response body for querying details about a traffic mirror session. |
   |                        |                                                                                                |                                                                    |
   |                        |                                                                                                | **Range**:                                                         |
   |                        |                                                                                                |                                                                    |
   |                        |                                                                                                | N/A                                                                |
   +------------------------+------------------------------------------------------------------------------------------------+--------------------------------------------------------------------+
   | request_id             | String                                                                                         | **Definition**:                                                    |
   |                        |                                                                                                |                                                                    |
   |                        |                                                                                                | Request ID.                                                        |
   |                        |                                                                                                |                                                                    |
   |                        |                                                                                                | **Range**:                                                         |
   |                        |                                                                                                |                                                                    |
   |                        |                                                                                                | N/A                                                                |
   +------------------------+------------------------------------------------------------------------------------------------+--------------------------------------------------------------------+

.. _createtrafficmirrorsession__response_trafficmirrorsession:

.. table:: **Table 5** TrafficMirrorSession

   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter                  | Type                  | Description                                                                                                                                                                |
   +============================+=======================+============================================================================================================================================================================+
   | id                         | String                | **Definition**:                                                                                                                                                            |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | ID of a traffic mirror session. After a traffic mirror session is created, a traffic mirror session ID is generated, which uniquely identifies the traffic mirror session. |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | **Range**:                                                                                                                                                                 |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | N/A                                                                                                                                                                        |
   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | project_id                 | String                | **Definition**:                                                                                                                                                            |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | ID of the project that a traffic mirror session belongs to.                                                                                                                |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | **Range**:                                                                                                                                                                 |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | N/A                                                                                                                                                                        |
   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | name                       | String                | **Definition**                                                                                                                                                             |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | Name of a traffic mirror session.                                                                                                                                          |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | **Range**                                                                                                                                                                  |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | N/A                                                                                                                                                                        |
   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | description                | String                | **Definition**                                                                                                                                                             |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | Description of a traffic mirror session.                                                                                                                                   |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | **Range**                                                                                                                                                                  |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | N/A                                                                                                                                                                        |
   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | traffic_mirror_filter_id   | String                | **Definition**:                                                                                                                                                            |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | ID of the traffic mirror filter that a traffic mirror session is associated with.                                                                                          |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | **Range**:                                                                                                                                                                 |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | N/A                                                                                                                                                                        |
   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | traffic_mirror_sources     | Array of strings      | **Definition**                                                                                                                                                             |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | IDs of the traffic mirror sources that a traffic mirror session is associated with. Elastic network interfaces can be used as the traffic mirror sources.                  |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | If a traffic mirroring session is associated with a traffic mirror source, the ID of the resource used as the mirror source is displayed in this parameter.                |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | **Range**                                                                                                                                                                  |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | N/A                                                                                                                                                                        |
   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | traffic_mirror_target_id   | String                | **Definition**                                                                                                                                                             |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | ID of the mirror target associated with a traffic mirror session. IDs of network interfaces and load balancers attached to an ECS can be used as mirror target IDs.        |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | **Range**                                                                                                                                                                  |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | N/A                                                                                                                                                                        |
   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | traffic_mirror_target_type | String                | **Definition**:                                                                                                                                                            |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | Type of the traffic mirror target that a traffic mirror session is associated with.                                                                                        |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | **Range**:                                                                                                                                                                 |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | -  **eni**: The mirror target is an elastic network interface.                                                                                                             |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | -  **elb**: The mirror target is a private network load balancer.                                                                                                          |
   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | virtual_network_id         | Integer               | **Definition**                                                                                                                                                             |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | VXLAN network identifier (VNI).                                                                                                                                            |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | A mirror target can be associated with multiple mirror sessions. The VNI is used to distinguish different mirror sessions for the mirror target.                           |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | **Range**                                                                                                                                                                  |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | 0 to 16777215                                                                                                                                                              |
   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | packet_length              | Integer               | **Definition**                                                                                                                                                             |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | The number of bytes that meet the mirror filter and will be mirrored.                                                                                                      |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | **Range**                                                                                                                                                                  |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | 1 to 1460 bytes                                                                                                                                                            |
   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | priority                   | Integer               | **Definition**                                                                                                                                                             |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | Priority of a mirror session.                                                                                                                                              |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | **Range**                                                                                                                                                                  |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | The value ranges from 1 to 32766. A smaller value indicates a higher priority.                                                                                             |
   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | enabled                    | Boolean               | **Definition**                                                                                                                                                             |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | Whether to enable a traffic mirror session.                                                                                                                                |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | **Range**                                                                                                                                                                  |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | -  **true**: The traffic mirror session is enabled.                                                                                                                        |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | -  **false**: The traffic mirror session is disabled.                                                                                                                      |
   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | type                       | String                | **Definition**                                                                                                                                                             |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | Type of the traffic mirror source that a traffic mirror session is associated with.                                                                                        |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | **Range**                                                                                                                                                                  |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | -  **eni**: network interface                                                                                                                                              |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | -  **eip**: EIP                                                                                                                                                            |
   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | created_at                 | String                | **Definition**                                                                                                                                                             |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | Time when a traffic mirror session was created.                                                                                                                            |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | **Range**                                                                                                                                                                  |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | N/A                                                                                                                                                                        |
   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | updated_at                 | String                | **Definition**                                                                                                                                                             |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | Time when a traffic mirror session was updated.                                                                                                                            |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | **Range**                                                                                                                                                                  |
   |                            |                       |                                                                                                                                                                            |
   |                            |                       | N/A                                                                                                                                                                        |
   +----------------------------+-----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Example Requests
----------------

Create a traffic mirror session named test-session.

.. code-block:: text

   POST http://{endpoint}/v3/{project_id}/vpc/traffic-mirror-sessions

   {
     "traffic_mirror_session" : {
       "name" : "test-session",
       "traffic_mirror_filter_id" : "b765ba87-c0b4-4f1a-9ec3-d5b1d1ddb137",
       "traffic_mirror_sources" : [ "6134900d-31a6-4b71-8453-dbca7f26982a" ],
       "traffic_mirror_target_id" : "c9f8acef-d550-4fbe-be7c-e8bfd3501dc1",
       "traffic_mirror_target_type" : "eni",
       "priority" : 11
     }
   }

Example Responses
-----------------

**Status code: 201**

.. code-block::

   {
     "traffic_mirror_session" : {
       "name" : "test-session",
       "created_at" : "2023-03-23T10:53:12.000+00:00",
       "updated_at" : "2023-03-23T10:53:12.000+00:00",
       "id" : "16538eda-7e94-4b90-b5f3-a653f62dc817",
       "project_id" : "7365fcd452924e398ec4cc1fe39c0d12",
       "description" : null,
       "traffic_mirror_filter_id" : "b765ba87-c0b4-4f1a-9ec3-d5b1d1ddb137",
       "traffic_mirror_sources" : [ "6134900d-31a6-4b71-8453-dbca7f26982a" ],
       "traffic_mirror_target_id" : "c9f8acef-d550-4fbe-be7c-e8bfd3501dc1",
       "traffic_mirror_target_type" : "eni",
       "virtual_network_id" : 1,
       "packet_length" : 96,
       "priority" : 11,
       "enabled" : true,
       "type" : "eni"
     },
     "request_id" : "9a880225-1d2f-461e-8d8e-1866bfda77db"
   }

Status Codes
------------

=========== ===========
Status Code Description
=========== ===========
201         Created
=========== ===========

Error Codes
-----------

See :ref:`Error Codes <vpc_api_0003>`.
