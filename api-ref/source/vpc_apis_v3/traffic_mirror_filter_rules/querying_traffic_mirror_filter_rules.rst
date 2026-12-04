:original_name: ListTrafficMirrorFilterRules.html

.. _ListTrafficMirrorFilterRules:

Querying Traffic Mirror Filter Rules
====================================

Function
--------

This API is used to query information about all traffic mirror filter rules, including the source and destination addresses and ports.

URI
---

GET /v3/{project_id}/vpc/traffic-mirror-filter-rules

.. table:: **Table 1** Path Parameters

   +-----------------+-----------------+-----------------+-----------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                     |
   +=================+=================+=================+=================================================================+
   | project_id      | Yes             | String          | **Definition**                                                  |
   |                 |                 |                 |                                                                 |
   |                 |                 |                 | ID of the project that a traffic mirror filter rule belongs to. |
   |                 |                 |                 |                                                                 |
   |                 |                 |                 | **Range**                                                       |
   |                 |                 |                 |                                                                 |
   |                 |                 |                 | N/A                                                             |
   |                 |                 |                 |                                                                 |
   |                 |                 |                 | **Constraints**                                                 |
   |                 |                 |                 |                                                                 |
   |                 |                 |                 | N/A                                                             |
   |                 |                 |                 |                                                                 |
   |                 |                 |                 | **Default Value**                                               |
   |                 |                 |                 |                                                                 |
   |                 |                 |                 | N/A                                                             |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------+

.. table:: **Table 2** Query Parameters

   +--------------------------+-----------------+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter                | Mandatory       | Type              | Description                                                                                                                                                                              |
   +==========================+=================+===================+==========================================================================================================================================================================================+
   | id                       | No              | Array of strings  | **Definition**                                                                                                                                                                           |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | ID of a traffic mirror filter rule. You can use this field to accurately filter traffic mirror filter rules. Multiple IDs can be specified for filtering.                                |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Range**                                                                                                                                                                                |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Constraints**                                                                                                                                                                          |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Default Value**                                                                                                                                                                        |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   +--------------------------+-----------------+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | action                   | No              | Array of strings  | **Definition**                                                                                                                                                                           |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | Action of a traffic mirror filter rule. You can use this field to filter traffic mirror filter rules. Multiple actions can be specified for filtering.                                   |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Range**                                                                                                                                                                                |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **accept** and **reject**                                                                                                                                                                |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Constraints**                                                                                                                                                                          |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Default Value**                                                                                                                                                                        |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   +--------------------------+-----------------+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | description              | No              | Array of strings  | **Definition**                                                                                                                                                                           |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | Description of a traffic mirror filter rule. You can use this field to filter traffic mirror filter rules. Multiple descriptions can be specified for filtering.                         |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Range**                                                                                                                                                                                |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Constraints**                                                                                                                                                                          |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Default Value**                                                                                                                                                                        |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   +--------------------------+-----------------+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | destination_cidr_block   | No              | Array of strings  | **Definition**                                                                                                                                                                           |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | Destination of a traffic mirror filter rule. You can use this field to filter traffic mirror filter rules. Multiple destinations can be specified for filtering.                         |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Range**                                                                                                                                                                                |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Constraints**                                                                                                                                                                          |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Default Value**                                                                                                                                                                        |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   +--------------------------+-----------------+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | destination_port_range   | No              | Array of strings  | **Definition**                                                                                                                                                                           |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | Destination port range of a traffic mirror filter rule. You can use this field to filter traffic mirror filter rules. Multiple destination port ranges can be specified for filtering.   |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Range**                                                                                                                                                                                |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Constraints**                                                                                                                                                                          |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Default Value**                                                                                                                                                                        |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   +--------------------------+-----------------+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | direction                | No              | Array of strings  | **Definition**                                                                                                                                                                           |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | Direction of a traffic mirror filter rule. You can use this field to filter traffic mirror filter rules. Multiple directions can be specified for filtering.                             |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Range**                                                                                                                                                                                |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | -  **ingress**: inbound traffic                                                                                                                                                          |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | -  **egress**: outbound traffic                                                                                                                                                          |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Constraints**                                                                                                                                                                          |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Default Value**                                                                                                                                                                        |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   +--------------------------+-----------------+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | priority                 | No              | Array of integers | **Definition**                                                                                                                                                                           |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | Priority of a traffic mirror filter rule. You can use this field to filter traffic mirror filter rules. Multiple priorities can be specified for filtering.                              |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Range**                                                                                                                                                                                |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | 1 to 65535                                                                                                                                                                               |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Constraints**                                                                                                                                                                          |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Default Value**                                                                                                                                                                        |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   +--------------------------+-----------------+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | protocol                 | No              | Array of strings  | **Definition**                                                                                                                                                                           |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | Network protocol in a traffic mirror filter rule. You can use this field to filter traffic mirror filter rules. Multiple protocols can be specified for filtering.                       |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Range**                                                                                                                                                                                |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | -  **tcp**: Traffic mirror filter rules with protocol set to TCP will be filtered.                                                                                                       |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | -  **udp**: Traffic mirror filter rules with protocol set to UDP will be filtered.                                                                                                       |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | -  **icmp**: Traffic mirror filter rules with protocol set to ICMP will be filtered.                                                                                                     |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | -  **icmpv6**: Traffic mirror filter rules with protocol set to ICMPv6 will be filtered.                                                                                                 |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | -  **all**: Traffic mirror rules with all protocols will be filtered.                                                                                                                    |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Constraints**                                                                                                                                                                          |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Default Value**                                                                                                                                                                        |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   +--------------------------+-----------------+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | source_cidr_block        | No              | Array of strings  | **Definition**                                                                                                                                                                           |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | Source of a traffic mirror filter rule. You can use this field to filter traffic mirror filter rules. Multiple sources can be specified for filtering.                                   |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Range**                                                                                                                                                                                |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Constraints**                                                                                                                                                                          |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Default Value**                                                                                                                                                                        |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   +--------------------------+-----------------+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | source_port_range        | No              | Array of strings  | **Definition**                                                                                                                                                                           |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | Source port range of a traffic mirror filter rule. You can use this field to filter traffic mirror filter rules. Multiple source port ranges can be specified for filtering.             |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Range**                                                                                                                                                                                |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Constraints**                                                                                                                                                                          |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Default Value**                                                                                                                                                                        |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   +--------------------------+-----------------+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | traffic_mirror_filter_id | No              | Array of strings  | **Definition**                                                                                                                                                                           |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | ID of the traffic mirror filter that a traffic mirror filter rule belongs to. You can use this field to filter traffic mirror filter rules. Multiple IDs can be specified for filtering. |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Range**                                                                                                                                                                                |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Constraints**                                                                                                                                                                          |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Default Value**                                                                                                                                                                        |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   +--------------------------+-----------------+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | limit                    | No              | Integer           | **Definition**                                                                                                                                                                           |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | Number of resources returned on each page.                                                                                                                                               |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Range**                                                                                                                                                                                |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | 0 to 2000                                                                                                                                                                                |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Constraints**                                                                                                                                                                          |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Default Value**                                                                                                                                                                        |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   +--------------------------+-----------------+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | marker                   | No              | String            | **Definition**                                                                                                                                                                           |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | Start resource ID of pagination query. If the parameter is left blank, only resources on the first page are queried.                                                                     |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Range**                                                                                                                                                                                |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | Security group ID.                                                                                                                                                                       |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Constraints**                                                                                                                                                                          |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | **Default Value**                                                                                                                                                                        |
   |                          |                 |                   |                                                                                                                                                                                          |
   |                          |                 |                   | N/A                                                                                                                                                                                      |
   +--------------------------+-----------------+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Request Parameters
------------------

None

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 3** Response body parameters

   +-----------------------------+------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
   | Parameter                   | Type                                                                                                             | Description                                             |
   +=============================+==================================================================================================================+=========================================================+
   | traffic_mirror_filter_rules | Array of :ref:`TrafficMirrorFilterRule <listtrafficmirrorfilterrules__response_trafficmirrorfilterrule>` objects | **Definition**:                                         |
   |                             |                                                                                                                  |                                                         |
   |                             |                                                                                                                  | Response body for querying traffic mirror filter rules. |
   |                             |                                                                                                                  |                                                         |
   |                             |                                                                                                                  | **Range**:                                              |
   |                             |                                                                                                                  |                                                         |
   |                             |                                                                                                                  | N/A                                                     |
   +-----------------------------+------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
   | page_info                   | :ref:`PageInfo <listtrafficmirrorfilterrules__response_pageinfo>` object                                         | **Definition**:                                         |
   |                             |                                                                                                                  |                                                         |
   |                             |                                                                                                                  | Pagination information.                                 |
   |                             |                                                                                                                  |                                                         |
   |                             |                                                                                                                  | **Range**:                                              |
   |                             |                                                                                                                  |                                                         |
   |                             |                                                                                                                  | N/A                                                     |
   +-----------------------------+------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+
   | request_id                  | String                                                                                                           | **Definition**:                                         |
   |                             |                                                                                                                  |                                                         |
   |                             |                                                                                                                  | Request ID.                                             |
   |                             |                                                                                                                  |                                                         |
   |                             |                                                                                                                  | **Range**:                                              |
   |                             |                                                                                                                  |                                                         |
   |                             |                                                                                                                  | N/A                                                     |
   +-----------------------------+------------------------------------------------------------------------------------------------------------------+---------------------------------------------------------+

.. _listtrafficmirrorfilterrules__response_trafficmirrorfilterrule:

.. table:: **Table 4** TrafficMirrorFilterRule

   +--------------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter                | Type                  | Description                                                                                                                                            |
   +==========================+=======================+========================================================================================================================================================+
   | id                       | String                | **Definition**:                                                                                                                                        |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | ID of a traffic mirror filter rule.                                                                                                                    |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | **Range**:                                                                                                                                             |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | N/A                                                                                                                                                    |
   +--------------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------+
   | project_id               | String                | **Definition**:                                                                                                                                        |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | ID of the project that a traffic mirror filter rule belongs to.                                                                                        |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | **Range**:                                                                                                                                             |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | N/A                                                                                                                                                    |
   +--------------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------+
   | description              | String                | **Definition**                                                                                                                                         |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | Description of a traffic mirror filter rule.                                                                                                           |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | **Range**                                                                                                                                              |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | N/A                                                                                                                                                    |
   +--------------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------+
   | traffic_mirror_filter_id | String                | **Definition**:                                                                                                                                        |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | ID of the traffic mirror filter that a traffic mirror filter rule belongs to.                                                                          |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | **Range**:                                                                                                                                             |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | N/A                                                                                                                                                    |
   +--------------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------+
   | direction                | String                | **Definition**:                                                                                                                                        |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | Traffic direction of a traffic mirror filter rule.                                                                                                     |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | **Range**:                                                                                                                                             |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | -  **ingress**: inbound traffic                                                                                                                        |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | -  **egress**: outbound traffic                                                                                                                        |
   +--------------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------+
   | source_cidr_block        | String                | **Definition**                                                                                                                                         |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | Source of a traffic mirror filter rule.                                                                                                                |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | **Range**                                                                                                                                              |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | -  A single IP address: IP address/mask                                                                                                                |
   |                          |                       |                                                                                                                                                        |
   |                          |                       |    -  Example IPv4 address: 192.168.10.10/32                                                                                                           |
   |                          |                       |                                                                                                                                                        |
   |                          |                       |    -  Example IPv6 address: 2002:50::44/128                                                                                                            |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | -  An IP address range in CIDR notation: IP address/mask                                                                                               |
   |                          |                       |                                                                                                                                                        |
   |                          |                       |    -  Example IPv4 CIDR block: 192.168.52.0/24                                                                                                         |
   |                          |                       |                                                                                                                                                        |
   |                          |                       |    -  Example IPv6 CIDR block: 2407:c080:802:469::/64                                                                                                  |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | -  All IP addresses                                                                                                                                    |
   |                          |                       |                                                                                                                                                        |
   |                          |                       |    -  0.0.0.0/0 represents all IPv4 addresses.                                                                                                         |
   |                          |                       |                                                                                                                                                        |
   |                          |                       |    -  ::/0 represents all IPv6 addresses.                                                                                                              |
   +--------------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------+
   | destination_cidr_block   | String                | **Definition**                                                                                                                                         |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | Destination of a traffic mirror filter rule.                                                                                                           |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | **Range**                                                                                                                                              |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | -  A single IP address: IP address/mask                                                                                                                |
   |                          |                       |                                                                                                                                                        |
   |                          |                       |    -  Example IPv4 address: 192.168.10.10/32                                                                                                           |
   |                          |                       |                                                                                                                                                        |
   |                          |                       |    -  Example IPv6 address: 2002:50::44/128                                                                                                            |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | -  An IP address range in CIDR notation: IP address/mask                                                                                               |
   |                          |                       |                                                                                                                                                        |
   |                          |                       |    -  Example IPv4 CIDR block: 192.168.52.0/24                                                                                                         |
   |                          |                       |                                                                                                                                                        |
   |                          |                       |    -  Example IPv6 CIDR block: 2407:c080:802:469::/64                                                                                                  |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | -  All IP addresses                                                                                                                                    |
   |                          |                       |                                                                                                                                                        |
   |                          |                       |    -  0.0.0.0/0 represents all IPv4 addresses.                                                                                                         |
   |                          |                       |                                                                                                                                                        |
   |                          |                       |    -  ::/0 represents all IPv6 addresses.                                                                                                              |
   +--------------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------+
   | source_port_range        | String                | **Definition**                                                                                                                                         |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | Source port range of a traffic mirror filter rule.                                                                                                     |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | **Range**                                                                                                                                              |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | 1 to 65535                                                                                                                                             |
   +--------------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------+
   | destination_port_range   | String                | **Definition**                                                                                                                                         |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | Destination port range of a traffic mirror filter rule.                                                                                                |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | **Range**                                                                                                                                              |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | 1 to 65535                                                                                                                                             |
   +--------------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------+
   | ethertype                | String                | **Definition**                                                                                                                                         |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | IP address version.                                                                                                                                    |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | **Range**                                                                                                                                              |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | -  **IPv4**: IPv4 traffic is supported.                                                                                                                |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | -  **IPv6**: IPv6 traffic is supported.                                                                                                                |
   +--------------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------+
   | protocol                 | String                | **Definition**:                                                                                                                                        |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | Network protocol type supported by traffic mirroring.                                                                                                  |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | **Range**:                                                                                                                                             |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | -  **tcp** : If you select TCP, you can customize the source and destination port ranges.                                                              |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | -  **udp**: If you select UDP, you can customize the source and destination port ranges.                                                               |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | -  **icmp**: If you set the IP address version to IPv4 and select ICMP, all ports are specified for source and destination port ranges by default.     |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | -  **icmpv6**: If you set the IP address version to IPv6 and select ICMPv6, all ports are specified for source and destination port ranges by default. |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | -  **all**: If you select **all**, all network protocols are supported and all ports are specified for source and destination port ranges by default.  |
   +--------------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------+
   | action                   | String                | **Definition**:                                                                                                                                        |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | Action of a traffic mirror filter rule.                                                                                                                |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | **Range**:                                                                                                                                             |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | -  **accept**                                                                                                                                          |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | -  **reject**                                                                                                                                          |
   +--------------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------+
   | priority                 | Integer               | **Definition**:                                                                                                                                        |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | Priority of a traffic mirror filter rule.                                                                                                              |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | **Range**:                                                                                                                                             |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | The value is from 1 to 65535. A smaller value indicates a higher priority.                                                                             |
   +--------------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------+
   | created_at               | String                | **Definition**                                                                                                                                         |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | Time when a traffic mirror filter rule was created.                                                                                                    |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | **Range**                                                                                                                                              |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | N/A                                                                                                                                                    |
   +--------------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------+
   | updated_at               | String                | **Definition**                                                                                                                                         |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | Time when a traffic mirror filter rule was updated.                                                                                                    |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | **Range**                                                                                                                                              |
   |                          |                       |                                                                                                                                                        |
   |                          |                       | N/A                                                                                                                                                    |
   +--------------------------+-----------------------+--------------------------------------------------------------------------------------------------------------------------------------------------------+

.. _listtrafficmirrorfilterrules__response_pageinfo:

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

Querying traffic mirror filter rules

.. code-block:: text

   GET http://{endpoint}/v3/{project_id}/vpc/traffic-mirror-filter-rules

Example Responses
-----------------

**Status code: 200**

.. code-block::

   {
     "request_id" : "38719a68-c7c1-4fe1-bf12-4bb049349174",
     "traffic_mirror_filter_rules" : [ {
       "created_at" : "2023-02-17T08:42:44Z",
       "updated_at" : "2023-02-17T08:42:44Z",
       "id" : "3daa97b5-ad58-477d-86a5-52b65257f94b",
       "project_id" : "7365fcd452924e398ec4cc1fe39c0d12",
       "description" : "",
       "traffic_mirror_filter_id" : "b765ba87-c0b4-4f1a-9ec3-d5b1d1ddb137",
       "direction" : "ingress",
       "protocol" : "icmpv6",
       "ethertype" : "IPv4",
       "action" : "accept",
       "priority" : 16
     } ],
     "page_info" : {
       "previous_marker" : "3daa97b5-ad58-477d-86a5-52b65257f94b",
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
