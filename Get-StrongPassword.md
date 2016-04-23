<h1 style="text-align: center;"><strong>Get-StrongPassword</strong></h1>
<h2><strong>Synopsis</strong></h2>
<p style="margin-left: 40px;">Generates a strong password</p>
<h2><strong>Syntax</strong></h2>
<pre style="margin-left: 40px;">Get-StrongPassword [-Length &lt;Int32&gt;] [-NumberOfSpecialCharacters &lt;Int32&gt;] [-InformationAction &lt;ActionPreference&gt;] [-InformationVariable &lt;String&gt;] [&lt;CommonParameters&gt;]

</pre>
<h2><strong>Description</strong></h2>
<p style="margin-left: 40px;">Generates a strong password based on the parameters provided</p>
<h2><strong>Parameters</strong></h2>
<h3><strong>-Length</strong> <em style="font-weight: 100;">&lt;Int32&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Length in Characters for the generated password to be.</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>False</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>named</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>10</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>False</td>
		</tr>
	</tbody>
</table>
<h3><strong>-NumberOfSpecialCharacters</strong> <em style="font-weight: 100;">&lt;Int32&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Number of special characters to include in the password, must be less than the length of the password</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>False</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>named</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>3</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>False</td>
		</tr>
	</tbody>
</table>
<h3><strong>-InformationAction</strong> <em style="font-weight: 100;">&lt;ActionPreference&gt;</em></h3>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>False</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>named</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>False</td>
		</tr>
	</tbody>
</table>
<h3><strong>-InformationVariable</strong> <em style="font-weight: 100;">&lt;String&gt;</em></h3>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>False</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>named</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>false</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>False</td>
		</tr>
	</tbody>
</table>
<h3>&lt;CommonParameters&gt;</h3>
<p style="margin-left: 40px;">This cmdlet supports the common parameters: Verbose, Debug,<br />
ErrorAction, ErrorVariable, WarningAction, WarningVariable,<br />
OutBuffer, PipelineVariable, and OutVariable. For more information, see<br />
about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>).</p>
<h2><strong>Inputs</strong></h2>
<p style="margin-left: 40px;"></p>
<p style="margin-left: 80px;"></p>
<h2><strong>Outputs</strong></h2>
<p style="margin-left: 40px;"></p>
<p style="margin-left: 80px;"></p>
<h2><strong>Notes</strong></h2>
<p style="margin-left: 40px;">This cmdlet does not do a lot currently, it only really generates a password based on System.Web.Security.Membership.GeneratePassword().</p>
<h2><strong>Examples</strong></h2>
<h3>Example 1</h3>
<pre style="margin-left: 40px;">PS C:\&gt; Get-StrongPassword</pre>
<pre style="margin-left: 40px;">QTJ(T?wwe)</pre>
<p style="margin-left: 40px;">Generates a password 10 characters long with 3 special characters</p>
<h3>Example 2</h3>
<pre style="margin-left: 40px;">PS C:\&gt; Get-StrongPassword  -Length 20 -NumberOfSpecialCharacters 5</pre>
<pre style="margin-left: 40px;">zPN&gt;C%.f/(l1aGq)n3Ze</pre>
<p style="margin-left: 40px;">Generates a password 20 characters long with 5 special characters</p>
<h2><strong>Related links</strong></h2>
