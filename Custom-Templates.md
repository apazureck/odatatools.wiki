## Introduction

Since version 2.0.0 of the OData Client generator it is possible to create your custom templates. Thus, you can create your own OData Client from your service to your liking, or modify an existing service to better fit your needs. The client generator is not limited to typescript anymore, too. Feel free to create a service you need in the language and framework you need.

The generator uses the `$metadata` of your OData Service (OData V4 so far) and converts it to an intermediate layer. In this layer the references made in your `$metadata` are substituted with the references to the complex or entity types. Therefore, specific type details can be acessed for example in the entity container.

*Updating:* After that the client generator will look for any .ot file in `.vscode/odatatools/templates` it can use. This file is referenced in the header of the service you are updating. *New Client*: The generator will look if there is any proxy.ot in `.vscode/odatatools/templates`. If no file is found it will copy the internal template (typescript with odatajs and Promises).

If the correct template is found it will cause handlebars to parse the template with the given data and replace the text of the currently opened file with the parsed result. After that the client is ready to use, if everything in the template matched.

<center>
<img src="https://raw.githubusercontent.com/apazureck/odatatools/master/wiki/clientGenerator.png" height="300">
</center>

## Layout of the intermediate layer

## Customizing templates

## Sharing templates

In future version a template repository is planned (probably on github) to share your template or get templates for your programming language. I am planning to create templates for ng4 with and without signalr and maybe C# using RestSharp. The target is to provide a simple to use odata service (as it was with WCF back then). Due date end of January 2018. If you have a template let me know, I'll upload it to the repo for now and reference it here.

See [Issue #23](https://github.com/apazureck/odatatools/issues/23) for a short introduction.