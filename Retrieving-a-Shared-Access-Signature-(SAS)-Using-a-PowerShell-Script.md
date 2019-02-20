Our repo includes a PowerShell script which can be utilized to quickly create a SAS key for your container of choice.

In order to use this script you must first install the Azure PowerShell Module, to do this run the following command in PowerShell with Administrator privileges:

`Install-Module -Name Az -AllowClobber`

Once installed you need to setup your Azure account using the following command:

`Connect-AzAccount`

Now that you have the module and your account is setup, the script should be usable, edit the fields in the script to match the container and type of permissions you're interested in and run the script to produce the SAS key.