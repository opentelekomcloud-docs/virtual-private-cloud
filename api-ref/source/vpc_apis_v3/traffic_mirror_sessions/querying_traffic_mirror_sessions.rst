:original_name: vpc_apiv3_0041.html

.. _vpc_apiv3_0041:

Querying Traffic Mirror Sessions
================================

Function
--------

This API is used to query information about all traffic mirror sessions, including the name and type.

URI
---

GET /v3/{project_id}/vpc/traffic-mirror-sessions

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

.. table:: **Table 2** Query Parameters

   +----------------------------+-----------------+-------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter                  | Mandatory       | Type              | Description                                                                                                                                                                          |
   +============================+=================+===================+======================================================================================================================================================================================+
   | id                         | No              | Array of strings  | **Definition**                                                                                                                                                                       |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | ID of a traffic mirror session. You can use this field to accurately filter traffic mirror sessions. Multiple IDs can be specified for filtering.                                    |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Constraints**                                                                                                                                                                      |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Range**                                                                                                                                                                            |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Default Value**                                                                                                                                                                    |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   +----------------------------+-----------------+-------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | name                       | No              | Array of strings  | **Definition**                                                                                                                                                                       |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | Name of a traffic mirror session. You can use this field to filter traffic mirror sessions. Multiple names can be specified for filtering.                                           |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Constraints**                                                                                                                                                                      |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Range**                                                                                                                                                                            |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Default Value**                                                                                                                                                                    |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   +----------------------------+-----------------+-------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | description                | No              | Array of strings  | **Definition**                                                                                                                                                                       |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | Description of a traffic mirror session. You can use this field to filter traffic mirror sessions. Multiple descriptions can be specified for filtering.                             |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Constraints**                                                                                                                                                                      |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Range**                                                                                                                                                                            |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Default Value**                                                                                                                                                                    |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   +----------------------------+-----------------+-------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | enabled                    | No              | Boolean           | **Definition**                                                                                                                                                                       |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | Whether a traffic mirror session is enabled. You can use this field to filter traffic mirror sessions. Only one value can be specified for filtering.                                |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Constraints**                                                                                                                                                                      |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Range**                                                                                                                                                                            |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | -  **true**: Filter traffic mirror sessions that are enabled.                                                                                                                        |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | -  **false**: Filter traffic mirror sessions that are disabled.                                                                                                                      |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Default Value**                                                                                                                                                                    |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   +----------------------------+-----------------+-------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | packet_length              | No              | Array of integers | **Definition**                                                                                                                                                                       |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | Packet length of a traffic mirror session. You can use this field to filter traffic mirror sessions. Multiple packet lengths can be specified for filtering.                         |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Constraints**                                                                                                                                                                      |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Range**                                                                                                                                                                            |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | 1 to 1460 bytes.                                                                                                                                                                     |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Default Value**                                                                                                                                                                    |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   +----------------------------+-----------------+-------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | priority                   | No              | Array of integers | **Definition**                                                                                                                                                                       |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | Priority of a traffic mirror session. You can use this field to filter traffic mirror sessions. Multiple priorities can be specified for filtering.                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Constraints**                                                                                                                                                                      |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Range**                                                                                                                                                                            |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | 1~32766                                                                                                                                                                              |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Default Value**                                                                                                                                                                    |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   +----------------------------+-----------------+-------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | traffic_mirror_filter_id   | No              | Array of strings  | **Definition**                                                                                                                                                                       |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | ID of the traffic mirror filter associated with a traffic mirror session. You can use this field to filter traffic mirror sessions. Multiple IDs can be specified for filtering.     |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Constraints**                                                                                                                                                                      |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Range**                                                                                                                                                                            |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Default Value**                                                                                                                                                                    |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   +----------------------------+-----------------+-------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | traffic_mirror_target_type | No              | Array of strings  | **Definition**                                                                                                                                                                       |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | Type of the traffic mirror target associated with a traffic mirror session. You can use this field to filter traffic mirror sessions. Multiple types can be specified for filtering. |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Constraints**                                                                                                                                                                      |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Range**                                                                                                                                                                            |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | -  **eni**: The mirror target is an elastic network interface.                                                                                                                       |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | -  **elb**: The mirror target is a private network load balancer.                                                                                                                    |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Default Value**                                                                                                                                                                    |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   +----------------------------+-----------------+-------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | traffic_mirror_target_id   | No              | Array of strings  | **Definition**                                                                                                                                                                       |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | ID of the traffic mirror target associated with a traffic mirror session. You can use this field to filter traffic mirror sessions. Multiple IDs can be specified for filtering.     |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Constraints**                                                                                                                                                                      |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Range**                                                                                                                                                                            |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Default Value**                                                                                                                                                                    |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   +----------------------------+-----------------+-------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | type                       | No              | Array of strings  | **Definition**                                                                                                                                                                       |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | Type of the traffic mirror source associated with a traffic mirror session. You can use this field to filter traffic mirror sessions. Multiple types can be specified for filtering. |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Constraints**                                                                                                                                                                      |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Range**                                                                                                                                                                            |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | -  **eni**: network interface                                                                                                                                                        |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | -  **eip**: EIP                                                                                                                                                                      |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Default Value**                                                                                                                                                                    |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   +----------------------------+-----------------+-------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | virtual_network_id         | No              | Array of integers | **Definition**                                                                                                                                                                       |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | VXLAN network identifier (VNI) of a traffic mirror session. You can use this field to filter traffic mirror sessions. Multiple VNIs can be specified for filtering.                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Constraints**                                                                                                                                                                      |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Range**                                                                                                                                                                            |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | 0 to 16777215                                                                                                                                                                        |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Default Value**                                                                                                                                                                    |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   +----------------------------+-----------------+-------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | limit                      | No              | Integer           | **Definition**                                                                                                                                                                       |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | Number of resources returned on each page.                                                                                                                                           |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Range**                                                                                                                                                                            |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | 0 to 2000                                                                                                                                                                            |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Constraints**                                                                                                                                                                      |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Default Value**                                                                                                                                                                    |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   +----------------------------+-----------------+-------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | marker                     | No              | String            | **Definition**                                                                                                                                                                       |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | Start resource ID of pagination query. If the parameter is left blank, only resources on the first page are queried.                                                                 |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Range**                                                                                                                                                                            |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | Security group ID.                                                                                                                                                                   |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Constraints**                                                                                                                                                                      |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | **Default Value**                                                                                                                                                                    |
   |                            |                 |                   |                                                                                                                                                                                      |
   |                            |                 |                   | N/A                                                                                                                                                                                  |
   +----------------------------+-----------------+-------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Request Parameters
------------------

None

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 3** Response body parameters

   +-------------------------+----------------------------------------------------------------------------------------------+-----------------------------------------------------+
   | Parameter               | Type                                                                                         | Description                                         |
   +=========================+==============================================================================================+=====================================================+
   | traffic_mirror_sessions | Array of :ref:`TrafficMirrorSession <vpc_apiv3_0041__response_trafficmirrorsession>` objects | **Definition**:                                     |
   |                         |                                                                                              |                                                     |
   |                         |                                                                                              | Response body for querying traffic mirror sessions. |
   |                         |                                                                                              |                                                     |
   |                         |                                                                                              | **Range**:                                          |
   |                         |                                                                                              |                                                     |
   |                         |                                                                                              | N/A                                                 |
   +-------------------------+----------------------------------------------------------------------------------------------+-----------------------------------------------------+
   | page_info               | :ref:`PageInfo <vpc_apiv3_0041__response_pageinfo>` object                                   | **Definition**:                                     |
   |                         |                                                                                              |                                                     |
   |                         |                                                                                              | Pagination information.                             |
   |                         |                                                                                              |                                                     |
   |                         |                                                                                              | **Range**:                                          |
   |                         |                                                                                              |                                                     |
   |                         |                                                                                              | N/A                                                 |
   +-------------------------+----------------------------------------------------------------------------------------------+-----------------------------------------------------+
   | request_id              | String                                                                                       | **Definition**:                                     |
   |                         |                                                                                              |                                                     |
   |                         |                                                                                              | Request ID.                                         |
   |                         |                                                                                              |                                                     |
   |                         |                                                                                              | **Range**:                                          |
   |                         |                                                                                              |                                                     |
   |                         |                                                                                              | N/A                                                 |
   +-------------------------+----------------------------------------------------------------------------------------------+-----------------------------------------------------+

.. _vpc_apiv3_0041__response_trafficmirrorsession:

.. table:: **Table 4** TrafficMirrorSession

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

.. _vpc_apiv3_0041__response_pageinfo:

.. table:: **Table 5** PageInfo

   +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------+
   | Parameter             | Type                  | Description                                                                                                |
   +=======================+=======================+============================================================================================================+
   | previous_marker       | String                | **Definition**:                                                                                            |
   |                       |                       |                                                                                                            |
   |                       |                       | The first record on the current page.                                                                      |
   |                       |                       |                                                                                                            |
   |                       |                       | **Range**:                                                                                                 |
   |                       |                       |                                                                                                            |
   |                       |                       | N/A                                                                                                        |
   +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------+
   | current_count         | Integer               | **Definition**:                                                                                            |
   |                       |                       |                                                                                                            |
   |                       |                       | Total number of resources on the current page.                                                             |
   |                       |                       |                                                                                                            |
   |                       |                       | **Range**:                                                                                                 |
   |                       |                       |                                                                                                            |
   |                       |                       | N/A                                                                                                        |
   +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------+
   | next_marker           | String                | **Definition**:                                                                                            |
   |                       |                       |                                                                                                            |
   |                       |                       | The last record on the current page. The **next_marker** field does not exist if the page is the last one. |
   |                       |                       |                                                                                                            |
   |                       |                       | **Range**:                                                                                                 |
   |                       |                       |                                                                                                            |
   |                       |                       | N/A                                                                                                        |
   +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------+

Example Requests
----------------

Querying traffic mirror sessions

.. code-block:: text

   GET http://{endpoint}/v3/{project_id}/vpc/traffic-mirror-sessions

Example Responses
-----------------

**Status code: 200**

.. code-block::

   {
     "request_id" : "f87354b7-eecd-4b64-87f6-bfd6430e33bd",
     "traffic_mirror_sessions" : [ {
       "name" : "test-session",
       "created_at" : "2023-03-14T08:44:12.000+00:00",
       "updated_at" : "2023-03-14T08:44:12.000+00:00",
       "id" : "6cc12480-5a92-4aed-99fb-07c52cc98961",
       "project_id" : "7365fcd452924e398ec4cc1fe39c0d12",
       "description" : "",
       "traffic_mirror_filter_id" : "b765ba87-c0b4-4f1a-9ec3-d5b1d1ddb137",
       "traffic_mirror_sources" : [ "6134900d-31a6-4b71-8453-dbca7f26982a" ],
       "traffic_mirror_target_id" : "029ab12b-dc38-4228-b146-44975bf55250",
       "traffic_mirror_target_type" : "eni",
       "virtual_network_id" : 1,
       "packet_length" : 96,
       "priority" : 9,
       "enabled" : true,
       "type" : "eni"
     } ],
     "page_info" : {
       "previous_marker" : "6cc12480-5a92-4aed-99fb-07c52cc98961",
       "current_count" : 1
     }
   }

Status Codes
------------

=========== ===========
Status Code Description
=========== ===========
200         OK
=========== ===========

Error Codes
-----------

See :ref:`Error Codes <vpc_api_0003>`.
