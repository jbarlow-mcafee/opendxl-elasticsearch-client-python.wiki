This sample stores a document to an Elasticsearch server via the Elasticsearch
_Index_ API. The sample then retrieves the contents of the stored document
via a call to the Elasticsearch _Get_ API. The sample displays the results of
the _Index_ and _Get_ calls.

For more information on the Elasticsearch _Index_ API, see the
[Elasticsearch Python Index API](https://elasticsearch-py.readthedocs.io/en/master/api.html#elasticsearch.Elasticsearch.index)
and [Elasticsearch REST Index API](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-index_.html)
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

    # Invoke the index method
    resp_dict = client.index(
        index=DOCUMENT_INDEX,
        doc_type=DOCUMENT_TYPE,
        id=DOCUMENT_ID,
        body={"message": "Hello from OpenDXL",
              "source": "Basic Index Example"})

    # Print out the response (convert dictionary to JSON for pretty printing)
    print("Response from index:\n{0}".format(
        MessageUtils.dict_to_json(resp_dict, pretty_print=True)))

    # Invoke the get method
    resp_dict = client.get(
        index=DOCUMENT_INDEX,
        doc_type=DOCUMENT_TYPE,
        id=DOCUMENT_ID)

    # Print out the response (convert dictionary to JSON for pretty printing)
    print("Response from get:\n{0}".format(
        MessageUtils.dict_to_json(resp_dict, pretty_print=True)))
```

Once a connection is established to the DXL fabric, an `ElasticsearchClient`
instance is created which will be used to invoke remote commands on the
Elasticsearch DXL service.

Next, the `index()` method is invoked with the _index_, type (_doc_type_), and
_id_ at which to store the document. The call also includes a _dict_
representing the _body_ of the document to store.

From the
[Elasticsearch Python Index API](https://elasticsearch-py.readthedocs.io/en/master/api.html#elasticsearch.Elasticsearch.index)
documentation:

> Adds or updates a typed JSON document in a specific index, making it
searchable.

The next step is to display the contents of the returned dictionary (_dict_)
which contains the results of the attempt to store the document.

To confirm that the document was stored properly, the `get()` method is invoked
to retrieve the information stored for the document. The method is invoked with
the same _index_, type (_doc_type_), and _id_ of the document used in the prior
call to the _index_ method.

From the
[Elasticsearch Python Get API](https://elasticsearch-py.readthedocs.io/en/master/api.html#elasticsearch.Elasticsearch.get)
documentation:

> Get a typed JSON document from the index based on its id.

The final step is to display the contents of the returned dictionary (_dict_)
which contains information for the stored document.

### Output

The output should appear similar to the following:

```
Response from index:
{
    "_id": "12345",
    "_index": "opendxl-elasticsearch-client-examples",
    "_shards": {
        "failed": 0,
        "successful": 1,
        "total": 2
    },
    "_type": "basic-example-doc",
    "_version": 1,
    "created": true,
    "result": "created"
}
Response from get:
{
    "_id": "12345",
    "_index": "opendxl-elasticsearch-client-examples",
    "_source": {
        "message": "Hello from OpenDXL",
        "source": "Basic Index Example"
    },
    "_type": "basic-example-doc",
    "_version": 1,
    "found": true
}
```
