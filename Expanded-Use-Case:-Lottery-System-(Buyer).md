</head>
<body>
<table>
<colgroup>
<col style="width: 17%" />
<col style="width: 82%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Use Case Title</strong></th>
<th>Participate in Lottery</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Actors/Users</strong></td>
<td>Buyer</td>
</tr>
<tr class="even">
<td colspan="2"><p><strong>Scenario/Description:</strong></p>
<ul>
<li><p>The buyer enters the lottery page.</p></li>
<li><p>A buyer can use coins or their free spin, to spin the wheel.</p></li>
<li><p>They get a random Item/Gift from the tier they land on. The probability of landing on each tier is weighted. But the Item/Gift in each tier has equal probability.</p></li>
<li><p>The system validates the prize they received.</p></li>
<li><p>The system sends them an email notification.</p></li>
<li><p>The system gives them the option to share their win.</p></li>
</ul></td>
</tr>
<tr class="odd">
<td colspan="2"><p><strong>Pre-condition:</strong></p>
<ul>
<li><p>The seller has set up the lottery.</p></li>
</ul></td>
</tr>
<tr class="even">
<td colspan="2"><p><strong>Post-condition:</strong></p>
<ul>
<li><p>The buyer gets their prize.</p></li>
</ul></td>
</tr>
<tr class="odd">
<td colspan="2"><p><strong>Exception:</strong></p>
<ul>
<li><p>The buyer is shown the message, “No lottery is happening right now” if no lottery is set up by the seller.</p></li>
<li><p>If the server disconnects during the spin, then flush out the data from that spin and return the coins to the buyer’s store wallet.</p></li>
</ul></td>
</tr>
</tbody>
</table>
<p> SY </p>
</body>
</html>