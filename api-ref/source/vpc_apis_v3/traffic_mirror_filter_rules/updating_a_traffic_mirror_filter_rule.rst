:original_name: UpdateTrafficMirrorFilterRule.html

.. _UpdateTrafficMirrorFilterRule:

Updating a Traffic Mirror Filter Rule
=====================================

Function
--------

This API is used to update the inbound and outbound rules of a mirror filter.

-  Inbound rules match the traffic received by a mirror source.

-  Outbound rules match the traffic sent by a mirror source.

URI
---

PUT /v3/{project_id}/vpc/traffic-mirror-filter-rules/{traffic_mirror_filter_rule_id}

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
   |                               |                 |                 | ID of a traffic mirror filter rule. You can call the API :ref:`Querying Traffic Mirror Filter Rules <listtrafficmirrorfilterrules>` to obtain the ID of the target traffic mirror filter rule, and then use this API to update the traffic mirror filter rule. |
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

.. table:: **Table 2** Request body parameters

   +----------------------------+-----------------+--------------------------------------------------------------------------------------------------------------------------------+-----------------------------+
   | Parameter                  | Mandatory       | Type                                                                                                                           | Description                 |
   +============================+=================+================================================================================================================================+=============================+
   | traffic_mirror_filter_rule | Yes             | :ref:`UpdateTrafficMirrorFilterRuleOption <updatetrafficmirrorfilterrule__request_updatetrafficmirrorfilterruleoption>` object | **Definition**              |
   |                            |                 |                                                                                                                                |                             |
   |                            |                 |                                                                                                                                | Traffic mirror filter rule. |
   |                            |                 |                                                                                                                                |                             |
   |                            |                 |                                                                                                                                | **Constraints**             |
   |                            |                 |                                                                                                                                |                             |
   |                            |                 |                                                                                                                                | N/A                         |
   |                            |                 |                                                                                                                                |                             |
   |                            |                 |                                                                                                                                | **Range**                   |
   |                            |                 |                                                                                                                                |                             |
   |                            |                 |                                                                                                                                | N/A                         |
   |                            |                 |                                                                                                                                |                             |
   |                            |                 |                                                                                                                                | **Default Value**           |
   |                            |                 |                                                                                                                                |                             |
   |                            |                 |                                                                                                                                | N/A                         |
   +----------------------------+-----------------+--------------------------------------------------------------------------------------------------------------------------------+-----------------------------+

.. _updatetrafficmirrorfilterrule__request_updatetrafficmirrorfilterruleoption:

.. table:: **Table 3** UpdateTrafficMirrorFilterRuleOption

   +------------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter              | Mandatory       | Type            | Description                                                                                                                                           |
   +========================+=================+=================+=======================================================================================================================================================+
   | description            | No              | String          | **Definition**                                                                                                                                        |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | Description of a traffic mirror filter rule.                                                                                                          |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Constraints**                                                                                                                                       |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | The value can contain 0 to 255 characters and cannot contain angle brackets (< or >).                                                                 |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Range**                                                                                                                                             |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | N/A                                                                                                                                                   |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Default Value**                                                                                                                                     |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | N/A                                                                                                                                                   |
   +------------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------------------------+
   | protocol               | No              | String          | **Definition**                                                                                                                                        |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | Network protocol type supported by the mirrored traffic.                                                                                              |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Constraints**                                                                                                                                       |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | N/A                                                                                                                                                   |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Range**                                                                                                                                             |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  **TCP**: If you select TCP, you can customize the source and destination port ranges.                                                              |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  **UDP**: If you select UDP, you can customize the source and destination port ranges.                                                              |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  **ICMP**: If you set IP address version to IPv4 and select ICMP, all ports are specified for source and destination port ranges by default.        |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  **ICMPV6**: If you set IP address version to IPv6 and select ICMPv6, all ports are specified for source and destination port ranges by default.    |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  **ALL**: If you select **ALL**, all network protocols are supported and all ports are specified for source and destination port ranges by default. |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Default Value**                                                                                                                                     |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | N/A                                                                                                                                                   |
   +------------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------------------------+
   | ethertype              | No              | String          | **Definition**                                                                                                                                        |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | Address protocol version of the mirrored traffic.                                                                                                     |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Constraints**                                                                                                                                       |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | N/A                                                                                                                                                   |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Range**                                                                                                                                             |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  **IPv4**                                                                                                                                           |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  **IPv6**                                                                                                                                           |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Default Value**                                                                                                                                     |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | N/A                                                                                                                                                   |
   +------------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------------------------+
   | source_cidr_block      | No              | String          | **Definition**                                                                                                                                        |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | Source address of the mirrored traffic.                                                                                                               |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Constraints**                                                                                                                                       |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | N/A                                                                                                                                                   |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Range**                                                                                                                                             |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  A single IP address: IP address/mask                                                                                                               |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 |    -  Example IPv4 address: 192.168.10.10/32                                                                                                          |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 |    -  Example IPv6 address: 2002:50::44/128                                                                                                           |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  An IP address range in CIDR notation: IP address/mask                                                                                              |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 |    -  Example IPv4 CIDR block: 192.168.52.0/24                                                                                                        |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 |    -  Example IPv6 CIDR block: 2407:c080:802:469::/64                                                                                                 |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  All IP addresses                                                                                                                                   |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 |    -  0.0.0.0/0 represents all IPv4 addresses.                                                                                                        |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 |    -  ::/0 represents all IPv6 addresses.                                                                                                             |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Default Value**                                                                                                                                     |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | N/A                                                                                                                                                   |
   +------------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------------------------+
   | destination_cidr_block | No              | String          | **Definition**                                                                                                                                        |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | Destination address of the mirrored traffic.                                                                                                          |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Constraints**                                                                                                                                       |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | N/A                                                                                                                                                   |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Range**                                                                                                                                             |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  A single IP address: IP address/mask                                                                                                               |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 |    -  Example IPv4 address: 192.168.10.10/32                                                                                                          |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 |    -  Example IPv6 address: 2002:50::44/128                                                                                                           |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  An IP address range in CIDR notation: IP address/mask                                                                                              |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 |    -  Example IPv4 CIDR block: 192.168.52.0/24                                                                                                        |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 |    -  Example IPv6 CIDR block: 2407:c080:802:469::/64                                                                                                 |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  All IP addresses                                                                                                                                   |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 |    -  0.0.0.0/0 represents all IPv4 addresses.                                                                                                        |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 |    -  ::/0 represents all IPv6 addresses.                                                                                                             |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Default Value**                                                                                                                                     |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | N/A                                                                                                                                                   |
   +------------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------------------------+
   | source_port_range      | No              | String          | **Definition**                                                                                                                                        |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | Source port range of the traffic.                                                                                                                     |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Constraints**                                                                                                                                       |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  Use a hyphen (-) to connect the start port and the end port, for example, 22-23. The end port cannot be smaller than the start port.               |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  If not specified or **1-65535** is specified, all ports are used.                                                                                  |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Range**                                                                                                                                             |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | 1 to 65535                                                                                                                                            |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Default Value**                                                                                                                                     |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | N/A                                                                                                                                                   |
   +------------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------------------------+
   | destination_port_range | No              | String          | **Definition**                                                                                                                                        |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | Destination port range of the traffic.                                                                                                                |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Constraints**                                                                                                                                       |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  Use a hyphen (-) to connect the start port and the end port, for example, 22-23. The end port cannot be smaller than the start port.               |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  If not specified or **1-65535** is specified, all ports are used.                                                                                  |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Range**                                                                                                                                             |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | 1 to 65535                                                                                                                                            |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Default Value**                                                                                                                                     |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | N/A                                                                                                                                                   |
   +------------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------------------------+
   | action                 | No              | String          | **Definition**                                                                                                                                        |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | Whether to accept or reject the mirrored traffic that meets the traffic mirror filter.                                                                |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Constraints**                                                                                                                                       |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | N/A                                                                                                                                                   |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Range**                                                                                                                                             |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  **accept**: The traffic is accepted and will be mirrored to the mirror target.                                                                     |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | -  **reject**: The traffic is rejected and will not be mirrored to the mirror target.                                                                 |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Default Value**                                                                                                                                     |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | N/A                                                                                                                                                   |
   +------------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------------------------+
   | priority               | No              | Integer         | **Definition**                                                                                                                                        |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | Priority of a traffic mirror filter rule. A smaller value indicates a higher priority.                                                                |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Constraints**                                                                                                                                       |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | N/A                                                                                                                                                   |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Range**                                                                                                                                             |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | 1 to 65535                                                                                                                                            |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | **Default Value**                                                                                                                                     |
   |                        |                 |                 |                                                                                                                                                       |
   |                        |                 |                 | N/A                                                                                                                                                   |
   +------------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------------------------------------+

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 4** Response body parameters

   +----------------------------+---------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
   | Parameter                  | Type                                                                                                    | Description                                                                |
   +============================+=========================================================================================================+============================================================================+
   | traffic_mirror_filter_rule | :ref:`TrafficMirrorFilterRule <updatetrafficmirrorfilterrule__response_trafficmirrorfilterrule>` object | **Definition**                                                             |
   |                            |                                                                                                         |                                                                            |
   |                            |                                                                                                         | Response body for querying the details about a traffic mirror filter rule. |
   |                            |                                                                                                         |                                                                            |
   |                            |                                                                                                         | **Range**                                                                  |
   |                            |                                                                                                         |                                                                            |
   |                            |                                                                                                         | N/A                                                                        |
   +----------------------------+---------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+
   | request_id                 | String                                                                                                  | **Definition**:                                                            |
   |                            |                                                                                                         |                                                                            |
   |                            |                                                                                                         | Request ID.                                                                |
   |                            |                                                                                                         |                                                                            |
   |                            |                                                                                                         | **Range**:                                                                 |
   |                            |                                                                                                         |                                                                            |
   |                            |                                                                                                         | N/A                                                                        |
   +----------------------------+---------------------------------------------------------------------------------------------------------+----------------------------------------------------------------------------+

.. _updatetrafficmirrorfilterrule__response_trafficmirrorfilterrule:

.. table:: **Table 5** TrafficMirrorFilterRule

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

Example Requests
----------------

Change action of the traffic mirror filter rule whose ID is 7c12805a-1b8d-40b5-ab23-a8fac480f2ec to reject.

.. code-block:: text

   PUT http://{endpoint}/v3/{project_id}/vpc/traffic-mirror-filter-rules/7c12805a-1b8d-40b5-ab23-a8fac480f2ec

   {
     "traffic_mirror_filter_rule" : {
       "source_port_range" : "80-90",
       "destination_cidr_block" : "192.168.1.0/24",
       "source_cidr_block" : "10.0.0.0/8",
       "action" : "reject"
     }
   }

Example Responses
-----------------

**Status code: 200**

.. code-block::

   {
     "request_id" : "197e0ed1-f59f-473b-9363-74666a7d3710",
     "traffic_mirror_filter_rule" : {
       "created_at" : "2023-03-09T13:14:47.000+00:00",
       "updated_at" : "2023-03-09T13:16:43.000+00:00",
       "id" : "7c12805a-1b8d-40b5-ab23-a8fac480f2ec",
       "project_id" : "7365fcd452924e398ec4cc1fe39c0d12",
       "description" : "",
       "traffic_mirror_filter_id" : "417d7317-6c17-4428-a0f3-997d3e2293a0",
       "direction" : "ingress",
       "protocol" : "icmp",
       "ethertype" : "IPv4",
       "source_cidr_block" : "10.0.0.0/8",
       "destination_cidr_block" : "192.168.1.0/24",
       "source_port_range" : "80-90",
       "destination_port_range" : null,
       "action" : "reject",
       "priority" : 23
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
