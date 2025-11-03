Download Link: https://assignmentchef.com/product/SOLVED-Assignment-2-Financia

<p></p>

	<p>
		<b><span>Assignment</span></b><b><span> </span></b><b><span>2</span></b><b><span> </span></b><b><span>:</span></b><b><span> </span></b><b><span>Financial Computing</span></b> 
	</p>
	<p>
		** Please&nbsp;note&nbsp;that&nbsp;no&nbsp;mark&nbsp;will&nbsp;be&nbsp;given&nbsp;if&nbsp;the&nbsp;answer&nbsp;does&nbsp;not&nbsp;follow&nbsp;the&nbsp;question&nbsp;requirements.
	</p>
	<p>
		<b><u>Question</u></b><b><u> </u></b><b><u>1</u></b><b><u> </u></b><b><u>-</u></b><b><u> </u></b><b><u>Requirements</u></b><b><u> </u></b><b><u>(80%)</u></b> 
	</p>
	<p>
		The objective of this question&nbsp;is to&nbsp;test&nbsp;your&nbsp;understanding&nbsp;of
	</p>
	<p>
		●&nbsp;financial&nbsp;modeling of yield curve construction&nbsp;process from different&nbsp;rate&nbsp;sources
	</p>
	<p>
		●&nbsp;to derive the discount factors of individual tenors from available financial instrument market&nbsp;rate,&nbsp;bootstrapping&nbsp;process and zero coupon yields&nbsp;computation
	</p>
	<p>
		You are provided with the liquid market&nbsp;instruments of&nbsp;HKD&nbsp;market:&nbsp;Cash&nbsp;Rates,&nbsp;FRA&nbsp;Rates&nbsp;and&nbsp;Swap&nbsp;Rates&nbsp;in&nbsp;below table.
	</p>
	<table class="17" border="1" cellspacing="0">
		<tbody>
			<tr>
				<td width="87" valign="top">
					<p>
						<b><span>Instrument</span></b><span></span> 
					</p>
				</td>
				<td width="67" valign="top">
					<p>
						<b><span>Tenor</span></b><span></span> 
					</p>
				</td>
				<td width="77" valign="top">
					<p>
						<b><span>Mid</span></b><b><span> </span></b><b><span>Rate</span></b><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="87" valign="top">
					<p>
						<span>CASH</span><span></span> 
					</p>
				</td>
				<td width="67" valign="top">
					<p>
						<span>1Wk</span><span></span> 
					</p>
				</td>
				<td width="77" valign="top">
					<p align="right">
						<span>2.500%</span><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="87" valign="top">
					<p>
						<span>CASH</span><span></span> 
					</p>
				</td>
				<td width="67" valign="top">
					<p>
						<span>1M</span><span></span> 
					</p>
				</td>
				<td width="77" valign="top">
					<p align="right">
						<span>2.900%</span><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="87" valign="top">
					<p>
						<span>CASH</span><span></span> 
					</p>
				</td>
				<td width="67" valign="top">
					<p>
						<span>2M</span><span></span> 
					</p>
				</td>
				<td width="77" valign="top">
					<p align="right">
						<span>3.000%</span><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="87" valign="top">
					<p>
						<span>CASH</span><span></span> 
					</p>
				</td>
				<td width="67" valign="top">
					<p>
						<span>3M</span><span></span> 
					</p>
				</td>
				<td width="77" valign="top">
					<p align="right">
						<span>3.100%</span><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="87" valign="top">
					<p>
						<span>FRA</span><span></span> 
					</p>
				</td>
				<td width="67" valign="top">
					<p>
						<span>1x4</span><span></span> 
					</p>
				</td>
				<td width="77" valign="top">
					<p align="right">
						<span>3.000%</span><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="87" valign="top">
					<p>
						<span>FRA</span><span></span> 
					</p>
				</td>
				<td width="67" valign="top">
					<p>
						<span>2x5</span><span></span> 
					</p>
				</td>
				<td width="77" valign="top">
					<p align="right">
						<span>2.900%</span><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="87" valign="top">
					<p>
						<span>FRA</span><span></span> 
					</p>
				</td>
				<td width="67" valign="top">
					<p>
						<span>3x6</span><span></span> 
					</p>
				</td>
				<td width="77" valign="top">
					<p align="right">
						<span>2.700%</span><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="87" valign="top">
					<p>
						<span>FRA</span><span></span> 
					</p>
				</td>
				<td width="67" valign="top">
					<p>
						<span>6x9</span><span></span> 
					</p>
				</td>
				<td width="77" valign="top">
					<p align="right">
						<span>2.600%</span><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="87" valign="top">
					<p>
						<span>SWAP</span><span></span> 
					</p>
				</td>
				<td width="67" valign="top">
					<p>
						<span>1Y</span><span></span> 
					</p>
				</td>
				<td width="77" valign="top">
					<p align="right">
						<span>2.500%</span><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="87" valign="top">
					<p>
						<span>SWAP</span><span></span> 
					</p>
				</td>
				<td width="67" valign="top">
					<p>
						<span>2Y</span><span></span> 
					</p>
				</td>
				<td width="77" valign="top">
					<p align="right">
						<span>2.200%</span><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="87" valign="top">
					<p>
						<span>SWAP</span><span></span> 
					</p>
				</td>
				<td width="67" valign="top">
					<p>
						<span>3Y</span><span></span> 
					</p>
				</td>
				<td width="77" valign="top">
					<p align="right">
						<span>2.100%</span><span></span> 
					</p>
				</td>
			</tr>
			<tr>
				<td width="87" valign="top">
					<p>
						<span>SWAP</span><span></span> 
					</p>
				</td>
				<td width="67" valign="top">
					<p>
						<span>4Y</span><span></span> 
					</p>
				</td>
				<td width="77" valign="top">
					<p align="right">
						<span>2.300%</span><span></span> 
					</p>
				</td>
			</tr>
		</tbody>
	</table>
	<p>
		Please&nbsp;Use&nbsp;Excel spreadsheet&nbsp;to&nbsp;build the&nbsp;HKD yield curve financial&nbsp;model&nbsp;based&nbsp;on&nbsp;the&nbsp;methodology&nbsp;introduced&nbsp;in the&nbsp;lecture. The&nbsp;model assumptions are&nbsp;listed out&nbsp;below.
	</p>
	<p>
		●&nbsp;Base&nbsp;date&nbsp;is&nbsp;1&nbsp;Sep&nbsp;2025
	</p>
	<p>
		●&nbsp;Day&nbsp;to&nbsp;Spot&nbsp;is&nbsp;2
	</p>
	<p>
		●&nbsp;Day/Year&nbsp;convention&nbsp;is&nbsp;ACT&nbsp;/&nbsp;365
	</p>
	<p>
		●&nbsp;Linear&nbsp;interpolation
	</p>
	<p>
		●&nbsp;Holiday effect&nbsp;is&nbsp;ignored
	</p>
	<p>
		●&nbsp;Zero coupon&nbsp;rate is assumed to&nbsp;be&nbsp;compounded&nbsp;on&nbsp;yearly&nbsp;basis
	</p>
	<p>
		The&nbsp;basic&nbsp;Excel&nbsp;Operators&nbsp;(e.g.&nbsp;+&nbsp;-&nbsp;* /&nbsp;^ etc) can&nbsp;be&nbsp;used.&nbsp;No&nbsp;Excel&nbsp;macro&nbsp;or&nbsp;programming&nbsp;is allowed&nbsp;in the spreadsheet&nbsp;model.&nbsp;No&nbsp;Excel function&nbsp;is allowed except&nbsp;SUM(),&nbsp;EDATE() and <span>vlookup(). </span><b><u>No</u></b><b><u> </u></b><b><u>rounding to figures outcome.</u></b><b> </b><b>Format of data</b><b> </b><b>p</b><b>resentation, all discount</b><b> </b><b>factors </b><b><u>display to 6 decimal</u></b><b><u> </u></b><b><u>points</u></b><b>, zero coupon</b><b> </b><b>rates </b><b><u>display</u></b><b><u> </u></b><b><u>to</u></b><b><u> </u></b><b><u>3</u></b><b><u> </u></b><b><u>decimal</u></b><b><u> </u></b><b><u>points</u></b><b><u> </u></b><b><u>in</u></b><b><u> </u></b><b><u>terms of</u></b><b><u> </u></b><b><u>percentage.</u></b>
	</p>

<p>
	You are&nbsp;required to show clearly the following&nbsp;sections&nbsp;in&nbsp;your&nbsp;Excel&nbsp;financial&nbsp;model:
</p>
<p>
	1) The&nbsp;rate&nbsp;source&nbsp;table&nbsp;(3.5%)
</p>
<p>
	2) The&nbsp;Cash&nbsp;rate&nbsp;discount&nbsp;factor&nbsp;for&nbsp;tenors&nbsp;per&nbsp;Appendix&nbsp;1&nbsp;(14%)
</p>
<p>
	3) The&nbsp;The&nbsp;FRA&nbsp;discount&nbsp;factor&nbsp;for&nbsp;tenors&nbsp;per&nbsp;Appendix&nbsp;1&nbsp;(14%)
</p>
<p>
	4) The&nbsp;Swap&nbsp;discount&nbsp;factor&nbsp;for&nbsp;tenors&nbsp;per&nbsp;Appendix&nbsp;1&nbsp;(31.5%)
</p>
<p>
	5) The&nbsp;discount&nbsp;factor&nbsp;and&nbsp;zero&nbsp;coupon&nbsp;rate&nbsp;per&nbsp;Appendix&nbsp;2&nbsp;(7%)
</p>
<p>
	6) Appropriate&nbsp;use&nbsp;of&nbsp;vlookup&nbsp;function&nbsp;for&nbsp;bootstrapping&nbsp;of&nbsp;FRA&nbsp;and&nbsp;IRS&nbsp;discount&nbsp;factors&nbsp;(10%)
</p>
<p>
	<b><i>APPENDIX</i></b><b><i> 1 -</i></b><b><i> </i></b><b><i>Tenor</i></b><b><i> </i></b><b><i>of</i></b><b><i> </i></b><b><i>respective</i></b><b><i> </i></b><b><i>Financial</i></b><b><i> </i></b><b><i>Instrument</i></b> 
</p>
<table class="17" border="1" cellspacing="0">
	<tbody>
		<tr>
			<td width="159" valign="top" colspan="2">
				<p>
					<b><span>Cash</span></b><b><span> </span></b><b><span>Rate</span></b><span></span> 
				</p>
			</td>
			<td width="158" valign="top" colspan="2">
				<p>
					<b><span>FRA</span></b><span></span> 
				</p>
			</td>
			<td width="292" valign="top" colspan="4">
				<p>
					<b><span>Swap</span></b><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="80" valign="top">
				<p>
					<span>From</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p>
					<span>To</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p>
					<span>From</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p>
					<span>To</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p>
					<span>From</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p>
					<span>To</span><span></span> 
				</p>
			</td>
			<td width="66" valign="top">
				<p>
					<span>From</span><span></span> 
				</p>
			</td>
			<td width="67" valign="top">
				<p>
					<span>To</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="80" valign="top">
				<p>
					<span>03-09-25</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-09-25</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-10-25</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-01-26</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-09-25</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-12-25</span><span></span> 
				</p>
			</td>
			<td width="66" valign="top">
				<p>
					<span>03-09-27</span><span></span> 
				</p>
			</td>
			<td width="67" valign="top">
				<p>
					<span>03-12-27</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="80" valign="top">
				<p>
					<span>03-09-25</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>10-09-25</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-11-25</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-02-26</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-12-25</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-03-26</span><span></span> 
				</p>
			</td>
			<td width="66" valign="top">
				<p>
					<span>03-12-27</span><span></span> 
				</p>
			</td>
			<td width="67" valign="top">
				<p>
					<span>03-03-28</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="80" valign="top">
				<p>
					<span>03-09-25</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-10-25</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-12-25</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-03-26</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-03-26</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-06-26</span><span></span> 
				</p>
			</td>
			<td width="66" valign="top">
				<p>
					<span>03-03-28</span><span></span> 
				</p>
			</td>
			<td width="67" valign="top">
				<p>
					<span>03-06-28</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="80" valign="top">
				<p>
					<span>03-09-25</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-11-25</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-03-26</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-06-26</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-06-26</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-09-26</span><span></span> 
				</p>
			</td>
			<td width="66" valign="top">
				<p>
					<span>03-06-28</span><span></span> 
				</p>
			</td>
			<td width="67" valign="top">
				<p>
					<span>03-09-28</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="80" valign="top">
				<p>
					<span>03-09-25</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-12-25</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-09-26</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-12-26</span><span></span> 
				</p>
			</td>
			<td width="66" valign="top">
				<p>
					<span>03-09-28</span><span></span> 
				</p>
			</td>
			<td width="67" valign="top">
				<p>
					<span>03-12-28</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="80" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-12-26</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-03-27</span><span></span> 
				</p>
			</td>
			<td width="66" valign="top">
				<p>
					<span>03-12-28</span><span></span> 
				</p>
			</td>
			<td width="67" valign="top">
				<p>
					<span>03-03-29</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="80" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-03-27</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-06-27</span><span></span> 
				</p>
			</td>
			<td width="66" valign="top">
				<p>
					<span>03-03-29</span><span></span> 
				</p>
			</td>
			<td width="67" valign="top">
				<p>
					<span>03-06-29</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="80" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-06-27</span><span></span> 
				</p>
			</td>
			<td width="79" valign="top">
				<p align="right">
					<span>03-09-27</span><span></span> 
				</p>
			</td>
			<td width="66" valign="top">
				<p>
					<span>03-06-29</span><span></span> 
				</p>
			</td>
			<td width="67" valign="top">
				<p>
					<span>03-09-29</span><span></span> 
				</p>
			</td>
		</tr>
	</tbody>
</table>
<p>
	<b>APPENDIX 2 - Yield Curve</b><b> </b><b>result</b><b> </b><b>per</b><b> </b><b>below</b><b> </b><b>date</b> 
</p>
<table class="17" border="1" cellspacing="0">
	<tbody>
		<tr>
			<td width="79" valign="top">
				<p>
					<span>Date</span><span></span> 
				</p>
			</td>
			<td width="75" valign="top">
				<p>
					<span>Date</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="79" valign="top">
				<p align="right">
					<span>03-09-25</span><span></span> 
				</p>
			</td>
			<td width="75" valign="top">
				<p>
					<span>03-09-26</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="79" valign="top">
				<p align="right">
					<span>10-09-25</span><span></span> 
				</p>
			</td>
			<td width="75" valign="top">
				<p>
					<span>03-12-26</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="79" valign="top">
				<p align="right">
					<span>03-10-25</span><span></span> 
				</p>
			</td>
			<td width="75" valign="top">
				<p>
					<span>03-03-27</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="79" valign="top">
				<p align="right">
					<span>03-11-25</span><span></span> 
				</p>
			</td>
			<td width="75" valign="top">
				<p>
					<span>03-06-27</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="79" valign="top">
				<p align="right">
					<span>03-12-25</span><span></span> 
				</p>
			</td>
			<td width="75" valign="top">
				<p>
					<span>03-09-27</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="79" valign="top">
				<p align="right">
					<span>03-01-26</span><span></span> 
				</p>
			</td>
			<td width="75" valign="top">
				<p>
					<span>03-12-27</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="79" valign="top">
				<p align="right">
					<span>03-02-26</span><span></span> 
				</p>
			</td>
			<td width="75" valign="top">
				<p>
					<span>03-03-28</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="79" valign="top">
				<p align="right">
					<span>03-03-26</span><span></span> 
				</p>
			</td>
			<td width="75" valign="top">
				<p>
					<span>03-06-28</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="79" valign="top">
				<p align="right">
					<span>03-06-26</span><span></span> 
				</p>
			</td>
			<td width="75" valign="top">
				<p>
					<span>03-09-28</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="79" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="75" valign="top">
				<p>
					<span>03-12-28</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="79" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="75" valign="top">
				<p>
					<span>03-03-29</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="79" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="75" valign="top">
				<p>
					<span>03-06-29</span><span></span> 
				</p>
			</td>
		</tr>
		<tr>
			<td width="79" valign="top">
				<p>
					<span> </span> 
				</p>
			</td>
			<td width="75" valign="top">
				<p>
					<span>03-09-29</span><span></span> 
				</p>
			</td>
		</tr>
	</tbody>
</table>
<p>
	<b><u>Question</u></b><b><u> </u></b><b><u>2 -</u></b><b><u> </u></b><b><u>Requirements</u></b><b><u> </u></b><b><u>(20%)</u></b> 
</p>
<p>
	The objective of this question&nbsp;is to test your&nbsp;understanding&nbsp;of&nbsp;interest&nbsp;rate&nbsp;swap&nbsp;(IRS)&nbsp;pricing&nbsp;model.
</p>
<p>
	You are&nbsp;provided with a&nbsp;HKD&nbsp;IRS&nbsp;with the&nbsp;following&nbsp;terms:
</p>
<p>
	Swap of&nbsp;Receive fixed,&nbsp;Pay floating
</p>
<p>
	Notional&nbsp;amount&nbsp;=&nbsp;HKD&nbsp;1&nbsp;million
</p>
<p>
	<b>Trade</b><b> </b><b>date</b><b> </b><b>of</b><b> </b><b>swap</b><b> </b><b>=</b><b> </b><b>1</b><b> </b><b>Sep</b><b> </b><b>2025</b> 
</p>
<p>
	Day to&nbsp;Spot&nbsp;=&nbsp;2
</p>
<p>
	<b>Maturity</b><b> </b><b>date</b><b> </b><b>of</b><b> </b><b>swap</b><b> </b><b>=</b><b> </b><b>3</b><b> </b><b>Sep</b><b> </b><b>2028</b> 
</p>
<p>
	Fixed&nbsp;leg&nbsp;payment&nbsp;frequency&nbsp;=&nbsp;HKD, quarterly, ACT/365
</p>
<p>
	Floating&nbsp;leg&nbsp;rate&nbsp;and&nbsp;payment&nbsp;frequency&nbsp;=&nbsp;HKD, 3&nbsp;month&nbsp;HIBOR, quarterly, 30/365
</p>
<p>
	Based&nbsp;on&nbsp;the&nbsp;HKD&nbsp;yield&nbsp;curve&nbsp;result&nbsp;from&nbsp;Question&nbsp;1, please&nbsp;compute&nbsp;the <b>IRS</b><b> </b><b>rate</b><b> </b>(i.e. the&nbsp;fixed&nbsp;leg&nbsp;rate) as&nbsp;of <b>1</b><b> </b><b>Sep</b><b> </b><b>2025.</b> 
</p>
<p>
	You are&nbsp;required to&nbsp;provide only the IRS&nbsp;pricing financial&nbsp;model&nbsp;using&nbsp;Excel&nbsp;based&nbsp;on&nbsp;the&nbsp;methodology introduced&nbsp;in the&nbsp;lecture.
</p>
<p align="justify">
	The financial model is based on the assumptions of linear interpolation,&nbsp;holiday effect&nbsp;is&nbsp;ignored. <b><u>No</u></b><b><u> </u></b><b><u>rounding to figures outcome.</u></b><b> </b><b>Format of data</b><b> </b><b>presentation,</b><b> all figures </b><b><u>display to</u></b><b><u> </u></b><b><u>6</u></b><b><u> </u></b><b> </b><b><u>decimal</u></b><b><u> </u></b><b><u>points</u></b><b>,</b><b> </b><b>interest rate </b><b><u>display to 3 decimal</u></b><b><u> </u></b><b><u>points</u></b><b><u> </u></b><b><u>in</u></b><b><u> </u></b><b><u>terms</u></b><b><u> </u></b><b><u>of</u></b><b><u> </u></b><b><u>percentage.</u></b> 
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com