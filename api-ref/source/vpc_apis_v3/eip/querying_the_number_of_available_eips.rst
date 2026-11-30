:original_name: CountEipAvailableResources.html

.. _CountEipAvailableResources:

Querying the Number of Available EIPs
=====================================

Function
--------

This API is used to query the number of available EIPs in a specified EIP pool.

URI
---

POST /v3/{project_id}/eip/resources/available

.. table:: **Table 1** Path Parameters

   +-----------------+-----------------+-----------------+----------------------------+
   | Parameter       | Mandatory       | Type            | Description                |
   +=================+=================+=================+============================+
   | project_id      | Yes             | String          | -  Definition: Project ID. |
   |                 |                 |                 |                            |
   |                 |                 |                 |    -  Range: N/A           |
   |                 |                 |                 |                            |
   |                 |                 |                 | Maximum: **32**            |
   +-----------------+-----------------+-----------------+----------------------------+

Request Parameters
------------------

.. table:: **Table 2** Request body parameters

   +-----------------+-----------------+-----------------+------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                        |
   +=================+=================+=================+====================================================================================+
   | type            | Yes             | String          | -  Definition: Type of a common pool.                                              |
   |                 |                 |                 |                                                                                    |
   |                 |                 |                 | -  Constraints: N/A                                                                |
   |                 |                 |                 |                                                                                    |
   |                 |                 |                 | -  Range: All common pool types                                                    |
   |                 |                 |                 |                                                                                    |
   |                 |                 |                 |    -  **5_bgp**: dynamic BGP EIP pool                                              |
   |                 |                 |                 |                                                                                    |
   |                 |                 |                 |    -  **5_sbgp**: static BGP EIP pool                                              |
   |                 |                 |                 |                                                                                    |
   |                 |                 |                 |    -  **5_testbgp**: IP address test pool                                          |
   |                 |                 |                 |                                                                                    |
   |                 |                 |                 | -  Default Value: N/A                                                              |
   +-----------------+-----------------+-----------------+------------------------------------------------------------------------------------+
   | limit           | No              | Integer         | Querying the number of remaining available IP addresses in a specified common pool |
   +-----------------+-----------------+-----------------+------------------------------------------------------------------------------------+

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 3** Response body parameters

   +-----------------------+-----------------------+-------------------------------------------------------------------+
   | Parameter             | Type                  | Description                                                       |
   +=======================+=======================+===================================================================+
   | result                | Integer               | -  Definition: Number of available IP addresses in a common pool. |
   +-----------------------+-----------------------+-------------------------------------------------------------------+

Example Requests
----------------

.. code-block::

   {
     "limit" : 5,
     "type" : "5_bgp"
   }

Example Responses
-----------------

**Status code: 200**

.. code-block::

   {
     "result" : 5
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
