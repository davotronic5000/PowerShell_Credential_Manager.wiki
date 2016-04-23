<h1 style="text-align: center;"><strong>Get-StoredCredential</strong></h1>
<h2><strong>Synopsis</strong></h2>
<p style="margin-left: 40px;">Gets stored credentials from the Windows Credential Store/Vault</p>
<h2><strong>Syntax</strong></h2>
<pre style="margin-left: 40px;">Get-StoredCredential [-Target &lt;String&gt;] [-Type &lt;Cred_Type&gt;] [-AsCredentialObject] [-InformationAction &lt;ActionPreference&gt;] [-InformationVariable &lt;String&gt;] [&lt;CommonParameters&gt;]

</pre>
<h2><strong>Description</strong></h2>
<p style="margin-left: 40px;">Gets stored credentials from the Windows Credential Store/Vault and returns as either a PSCredential object or as a Credential Object</p>
<h2><strong>Parameters</strong></h2>
<h3><strong>-Target</strong> <em style="font-weight: 100;">&lt;String&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">The command will only return credentials with the specified target</p>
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
			<td>true (ByValue)</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>False</td>
		</tr>
	</tbody>
</table>
<h3><strong>-Type</strong> <em style="font-weight: 100;">&lt;Cred_Type&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Specifies the type of credential to return, possible values are [GENERIC, DOMAIN_PASSWORD, DOMAIN_CERTIFICATE, DOMAIN_VISIBLE_PASSWORD, GENERIC_CERTIFICATE,   DOMAIN_EXTENDED, MAXIMUM, MAXIMUM_EX]</p>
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
			<td>GENERIC</td>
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
<h3><strong>-AsCredentialObject</strong> <em style="font-weight: 100;">&lt;SwitchParameter&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Switch to return the credentials as Credential objects instead of the default PSObject</p>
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
			<td>false</td>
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
<p style="margin-left: 40px;">Credential object, contains more data and returns the password as plain text</p>
<h2><strong>Examples</strong></h2>
<h3>Example 1</h3>
<pre style="margin-left: 40px;">PS C:\&gt; Get-StoredCredential -Target Server01</pre>
<pre style="margin-left: 40px;">UserName                      Password
--------                      --------
test-user System.Security.SecureString</pre>
<p style="margin-left: 40px;">Returns credentials for Server01 as a PSCredential object</p>
<h3>Example 2</h3>
<pre style="margin-left: 40px;">PS C:\&gt; Get-StoredCredential -Target Server01 -AsCredentialObject</pre>
<pre style="margin-left: 40px;">Flags          : 0
Type           : GENERIC
TargetName     : server01
Comment        : 
LastWritten    : 23/04/2016 10:01:37
PaswordSize    : 18
Password       : Password1
Persist        : ENTERPRISE
AttributeCount : 0
Attributes     : 0
TargetAlias    : 
UserName       : test-user</pre>
<p style="margin-left: 40px;">Returns credentials for Server01 as a Credential object</p>
<h2><strong>Related links</strong></h2>


