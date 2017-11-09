This sample deletes a document from an Elasticsearch server via the
Elasticsearch _Delete_ API and displays the results of the delete request.

For more information on the Elasticsearch _Delete_ API, see the
[Elasticsearch Python Delete API](https://elasticsearch-py.readthedocs.io/en/master/api.html#elasticsearch.Elasticsearch.delete)
and [Elasticsearch REST Delete API](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-delete.html)
documentation.

### Sample Code

The majority of the sample code is shown below:

```python
# Create the client
with DxlClient(config) as dxl_client:

    # Connect to the fabric
    dxl_client.connect()

    logger.info("Connected to DXL fabric.")

    # Create client wrapper
    client = ElasticsearchClient(dxl_client)

    try:
        # Invoke the delete method
        resp_dict = client.delete(
            index=DOCUMENT_INDEX,
            doc_type=DOCUMENT_TYPE,
            id=DOCUMENT_ID)

        # Print out the response (convert dictionary to JSON for pretty
        # printing)
        print("Response from delete:\n{0}".format(
            MessageUtils.dict_to_json(resp_dict, pretty_print=True)))
    except NotFoundError:
        print("Requested document was not found on the server")
```

Once a connection is established to the DXL fabric, an `ElasticsearchClient`
instance is created which will be used to invoke remote commands on the
Elasticsearch DXL service.

Next, the `delete()` method is invoked with the _index_, type (_doc_type_), and
_id_ of the document to delete.

From the
[Elasticsearch Python Delete API](https://elasticsearch-py.readthedocs.io/en/master/api.html#elasticsearch.Elasticsearch.delete)
documentation:

> Delete a typed JSON document from a specific index based on its id.

If the document to be deleted does not exist on the Elasticsearch server at the
time the sample is run, the `delete()` method will raise an
`elasticsearch.exceptions.NotFoundError` exception. In this case, the
sample catches the exception, displays an error message, and exits.

If the document to be deleted does exist on the Elasticsearch server at the
time the sample is run, the final step is to display the contents of the
returned dictionary (_dict_) which contains the results of the attempt to
delete the document.

### Output

If the document was previously stored via running the
[Basic Index Example](Basic-Index), the output should appear similar to the
following:

```
Response from delete:
{
    "_id": "12345",
    "_index": "opendxl-elasticsearch-client-examples",
    "_shards": {
        "failed": 0,
        "successful": 2,
        "total": 2
    },
    "_type": "basic-example-doc",
    "_version": 2,
    "found": true,
    "result": "deleted"
}
```

If the document to be deleted does not exist on the Elasticsearch server at the
time the sample is run, the output should appear similar to the following:

```
Requested document was not found on the server
```
