    <auditgroup name="AUDIT_GROUP_NAME">
	<audit name="SINGLE_AUDIT_NAME">
		<sqlcommand>
    <![CDATA[
    YOUR_QUERY
    ]]>
		</sqlcommand>
		<sqltype>0</sqltype>
		<connectionstring>YOUR_CONNECTION_STRING</connectionstring>
		<emails>
			<email>YOUR_EMAIL</email>
		</emails>
		<smtp>
			<sourceEmail>EMAIL</sourceEmail>
			<address>SMTP_ADDRESS</address>
			<port>25</port>
			<usessl>false</usessl>
			<smtpcredentials>
				<username>SMTP_USER_NAME</username>
				<password>SMTP_PASSWORD</password>
			</smtpcredentials>
		</smtp>
		<tests>			
			<test>
				<column>Colum name to test against</column>
				<criteria>COUNTROWS</criteria>
				<operator>&gt;</operator>
				<testreturnedrows>true</testreturnedrows>
				<failiftrue>true</failiftrue>
				<usecriteria>false</usecriteria>
				<rowcount>0</rowcount>
				<instructions>Your instructions here</instructions>
				<includedatainemail>true</includedatainemail>
				<reportTemplate>PICK_COLOR_FROM_TableTemplates.json</reportTemplate>
				<testrunon>YOUR_SERVER</testrunon>
			</test>
		</tests>
	</audit>
</auditgroup>