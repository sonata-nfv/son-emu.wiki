This page describes the dummy gatekeeper API. This gatekeeper fakes the original platform gatekeeper during development SDK tools like son-push. 

It is also able to deploy our example service package (not any arbitrary service package!) in the emulator for the Y1 demo.

_Note: This API should converge to the API of the original GK as much as possible!_

## REST API:
<table>
<th>
<td>Endpoint:</td>
<td>Method:</td>
<td>Header:</td>
<td>Body:</td>
</th>
<tr>
<td>/package</td>
<td>POST</td>
<td>-</td>
<td>?</td>
</tr>

</table>