//This function can be used to clear the message in the queues
`Function Delete-PrivateQueueMessages`
`{`
    `param ([string] $Queue = "*",[string] $Server = $env:COMPUTERNAME);`

    `$title = "Purge Queues";`
    `$message =  [string]::Format("Do you want to purge the messages in Queues, matching pattern: 'private$\{0}' on Server: '{1}' ?",$Queue,$Server)`
    `$yes = New-Object System.Management.Automation.Host.ChoiceDescription "&Yes", "Deletes messages in queues."`
    `$no = New-Object System.Management.Automation.Host.ChoiceDescription "&No", "Retains messages in queues."`
    `$options = [System.Management.Automation.Host.ChoiceDescription[]]($yes, $no)`
    `$result = $host.ui.PromptForChoice($title, $message, $options, 0) `
    `switch ($result)`
    `{`
        `0 {`
            `[void][Reflection.Assembly]::LoadWithPartialName("System.Messaging")`
            `[System.Messaging.MessageQueue]::GetPrivateQueuesByMachine($Server) |`
                                     `Where-Object { $_.QueueName -like "private$\"+$Queue; } | `
                                     `ForEach-Object {  $_.Purge(); "Cleared "+ $_.QueueName; }}`
        `1 {"No messages purged."}`
    `}`
`}`

//This function can be used to delete the queues on a machine.
`Function Delete-PrivateQueue`
`{`
    `param ([string] $Queue = "*",[string] $Server = $env:COMPUTERNAME);`
    `$title = "Purge Queues"`
    `$message =  [string]::Format("Do you want to delete Queues, matching pattern: 'private$\{0}' on Server: '{1}' ?",$Queue,$Server);`
    `$yes = New-Object System.Management.Automation.Host.ChoiceDescription "&Yes", ``
    `"Deletes queues."`
    `$no = New-Object System.Management.Automation.Host.ChoiceDescription "&No", ``
    `"Retains queues."`
    `$options = [System.Management.Automation.Host.ChoiceDescription[]]($yes, $no)`
    `$result = $host.ui.PromptForChoice($title, $message, $options, 0) `
    `switch ($result)`
    `{`
        `0 {`
            `[void][Reflection.Assembly]::LoadWithPartialName("System.Messaging")`
            `[System.Messaging.MessageQueue]::GetPrivateQueuesByMachine($Server) | `
                                              `Where-Object {$_.QueueName -like "private$\"+$Queue}| `
                                              `ForEach-Object{[System.Messaging.MessageQueue]::Delete($_.Path); "Deleted "+ $_.QueueName;}`
          `}`
        `1 {"No queues deleted."}`
    `}   `
`}`