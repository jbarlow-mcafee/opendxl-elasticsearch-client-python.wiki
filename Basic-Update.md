This sample updates a document to an Elasticsearch server via the Elasticsearch
_Update_ API. The sample then retrieves the contents of the updated document
via a call to the Elasticsearch _Get_ API. The sample displays the results of
the _Update_ and _Get_ calls.

For more information on the Elasticsearch _Update_ API, see the
[Elasticsearch Python Update API](https://elasticsearch-py.readthedocs.io/en/master/api.html#elasticsearch.Elasticsearch.update)
and [Elasticsearch REST Update API](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-update.html)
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
        # Invoke the update method
        resp_dict = client.update(
            index=DOCUMENT_INDEX,
            doc_type=DOCUMENT_TYPE,
            id=DOCUMENT_ID,
            body={"doc": {"source": "Basic Update Example"}})
    except NotFoundError:
        print("Requested document was not found on the server")
        sys.exit(1)

    # Print out the response (convert dictionary to JSON for pretty printing)
    print("Response from update:\n{0}".format(
        MessageUtils.dict_to_json(resp_dict, pretty_print=True)))

    # Invoke the get method
    resp_dict = client.get(
        index=DOCUMENT_INDEX,
        doc_type=DOCUMENT_TYPE,
        id=DOCUMENT_ID)

    print("Response from get:\n{0}".format(
        MessageUtils.dict_to_json(resp_dict, pretty_print=True)))
```

Once a connection is established to the DXL fabric, an `ElasticsearchClient`
instance is created which will be used to invoke remote commands on the
Elasticsearch DXL service.

Next, the `update()` method is invoked with the _index_, type (_doc_type_), and
_id_ of the document to update. The call also includes a _dict_ representing
the portion of the document _body_ to update.

From the
[Elasticsearch Python Update API](https://elasticsearch-py.readthedocs.io/en/master/api.html#elasticsearch.Elasticsearch.update)
documentation:

> Update a document based on a script or partial data provided.

If the document to be updated does not exist on the Elasticsearch server at the
time the sample is run, the `update()` method will raise an
`elasticsearch.exceptions.NotFoundError` exception. In this case, the sample
catches the exception, displays an error message, and exits.

If the document to be updated does exist on the Elasticsearch server at the
time the sample is run, the next step is to display the contents of the
returned dictionary (_dict_) which contains the results of the attempt to
update the document.

To confirm that the document was updated properly, the `get()` method is
invoked to retrieve the information updated for the document. The method is
invoked with the same _index_, type (_doc_type_), and _id_ of the document used
in the prior call to the `update()` method.

From the
[Elasticsearch Python Get API](https://elasticsearch-py.readthedocs.io/en/master/api.html#elasticsearch.Elasticsearch.get)
documentation:

> Get a typed JSON document from the index based on its id.

The final step is to display the contents of the returned dictionary (_dict_)
which contains information for the updated document.

### Output

If the document was previously stored via running the
[Basic Index Example](Basic-Index), the output should appear similar to the
following:

```
Response from update:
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
    "result": "updated"
}
Response from get:
{
    "_id": "12345",
    "_index": "opendxl-elasticsearch-client-examples",
    "_source": {
        "message": "Hello from OpenDXL",
        "source": "Basic Update Example"
    },
    "_type": "basic-example-doc",
    "_version": 2,
    "found": true
}
```

If the document to be updated does not exist on the Elasticsearch server at the
time the sample is run, the output should appear similar to the following:

```
Requested document was not found on the server
```
