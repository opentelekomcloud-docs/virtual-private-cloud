:original_name: DeleteSubNetworkInterface.html

.. _DeleteSubNetworkInterface:

Deleting a Supplementary Network Interface
==========================================

Function
--------

This API is used to delete a supplementary network interface that is no longer required.

URI
---

DELETE /v3/{project_id}/vpc/sub-network-interfaces/{sub_network_interface_id}

.. table:: **Table 1** Path Parameters

   +--------------------------+-----------------+-----------------+----------------------------------------------------------------------+
   | Parameter                | Mandatory       | Type            | Description                                                          |
   +==========================+=================+=================+======================================================================+
   | project_id               | Yes             | String          | **Definition**                                                       |
   |                          |                 |                 |                                                                      |
   |                          |                 |                 | ID of the project that a supplementary network interface belongs to. |
   |                          |                 |                 |                                                                      |
   |                          |                 |                 | **Range**                                                            |
   |                          |                 |                 |                                                                      |
   |                          |                 |                 | N/A                                                                  |
   |                          |                 |                 |                                                                      |
   |                          |                 |                 | **Constraints**                                                      |
   |                          |                 |                 |                                                                      |
   |                          |                 |                 | N/A                                                                  |
   |                          |                 |                 |                                                                      |
   |                          |                 |                 | **Default Value**                                                    |
   |                          |                 |                 |                                                                      |
   |                          |                 |                 | N/A                                                                  |
   +--------------------------+-----------------+-----------------+----------------------------------------------------------------------+
   | sub_network_interface_id | Yes             | String          | **Definition**                                                       |
   |                          |                 |                 |                                                                      |
   |                          |                 |                 | ID of a supplementary network interface.                             |
   |                          |                 |                 |                                                                      |
   |                          |                 |                 | **Range**                                                            |
   |                          |                 |                 |                                                                      |
   |                          |                 |                 | N/A                                                                  |
   |                          |                 |                 |                                                                      |
   |                          |                 |                 | **Constraints**                                                      |
   |                          |                 |                 |                                                                      |
   |                          |                 |                 | N/A                                                                  |
   |                          |                 |                 |                                                                      |
   |                          |                 |                 | **Default Value**                                                    |
   |                          |                 |                 |                                                                      |
   |                          |                 |                 | N/A                                                                  |
   +--------------------------+-----------------+-----------------+----------------------------------------------------------------------+

Request Parameters
------------------

None

Response Parameters
-------------------

**Status code: 204**

None

Example Requests
----------------

Delete the supplementary network interfaces whose ID is **2be868f2-f7c9-48db-abc0-eea0b9105b0**.

.. code-block:: text

   DELETE https://{Endpoint}/v3/8c6fb137a48a428aaf9a0229dca4edb3/vpc/sub-network-interfaces/2be868f2-f7c9-48db-abc0-eea0b9105b0d

Example Responses
-----------------

None

Status Codes
------------

+-------------+---------------------------------------------------------------------------------------------------------+
| Status Code | Description                                                                                             |
+=============+=========================================================================================================+
| 204         | Normal response to the DELETE operation. For more status codes, see :ref:`Status Codes <vpc_api_0002>`. |
+-------------+---------------------------------------------------------------------------------------------------------+

Error Codes
-----------

See :ref:`Error Codes <vpc_api_0003>`.
