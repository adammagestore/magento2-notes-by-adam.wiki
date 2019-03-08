1. In your custom module, create a file called: _events.xml_
2. Add below code into _events.xml_ to catch event:

`<?xml version="1.0"?>`

`<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Event/etc/events.xsd">`

`<event name="sales_model_service_quote_submit_before">`

        `<observer name="inventoryreport_sales_convert_quote_to_order" instance="Magestore\Inventoryreport\Observer\Sales\SalesEventQuoteSubmitBeforeObserver"/>`

    `</event>`

`</config>`