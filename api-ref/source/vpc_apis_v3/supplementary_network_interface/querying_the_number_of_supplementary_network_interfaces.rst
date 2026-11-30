:original_name: ShowSubNetworkInterfacesQuantity.html

.. _ShowSubNetworkInterfacesQuantity:

Querying the Number of Supplementary Network Interfaces
=======================================================

Function
--------

This API is used to query the number of supplementary network interfaces of a tenant.

URI
---

GET /v3/{project_id}/vpc/sub-network-interfaces/count

.. table:: **Table 1** Path Parameters

   +-----------------+-----------------+-----------------+----------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                          |
   +=================+=================+=================+======================================================================+
   | project_id      | Yes             | String          | **Definition**                                                       |
   |                 |                 |                 |                                                                      |
   |                 |                 |                 | ID of the project that a supplementary network interface belongs to. |
   |                 |                 |                 |                                                                      |
   |                 |                 |                 | **Range**                                                            |
   |                 |                 |                 |                                                                      |
   |                 |                 |                 | N/A                                                                  |
   |                 |                 |                 |                                                                      |
   |                 |                 |                 | **Constraints**                                                      |
   |                 |                 |                 |                                                                      |
   |                 |                 |                 | N/A                                                                  |
   |                 |                 |                 |                                                                      |
   |                 |                 |                 | **Default Value**                                                    |
   |                 |                 |                 |                                                                      |
   |                 |                 |                 | N/A                                                                  |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------+

Request Parameters
------------------

None

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 2** Response body parameters

   +------------------------+-----------------------+---------------------------------------------+
   | Parameter              | Type                  | Description                                 |
   +========================+=======================+=============================================+
   | request_id             | String                | **Definition**:                             |
   |                        |                       |                                             |
   |                        |                       | Request ID.                                 |
   |                        |                       |                                             |
   |                        |                       | **Range**:                                  |
   |                        |                       |                                             |
   |                        |                       | N/A                                         |
   +------------------------+-----------------------+---------------------------------------------+
   | sub_network_interfaces | Integer               | **Definition**:                             |
   |                        |                       |                                             |
   |                        |                       | Number of supplementary network interfaces. |
   |                        |                       |                                             |
   |                        |                       | **Range**:                                  |
   |                        |                       |                                             |
   |                        |                       | N/A                                         |
   +------------------------+-----------------------+---------------------------------------------+

Example Requests
----------------

Querying the number of supplementary network interfaces

.. code-block:: text

   GET https://{Endpoint}/v3/8c6fb137a48a428aaf9a0229dca4edb3/vpc/sub-network-interfaces/count

Example Responses
-----------------

**Status code: 200**

.. code-block::

   {
     "sub_network_interfaces" : 2,
     "request_id" : "4a79f1f7-67eb-43be-a8be-eb57ba894f90"
   }

Status Codes
------------

+-------------+------------------------------------------------------------------------------------------------------+
| Status Code | Description                                                                                          |
+=============+======================================================================================================+
| 200         | Normal response to the GET operation. For more status codes, see :ref:`Status Codes <vpc_api_0002>`. |
+-------------+------------------------------------------------------------------------------------------------------+

Error Codes
-----------

See :ref:`Error Codes <vpc_api_0003>`.
