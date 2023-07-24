### Description
* API Server Check
* Total Naxion Blocks


### Request
* auth type : Bearer,
* Bearer: { key: token, value: Access_Token, type: string},
* method type: GET,
* Header : [ ],
* Body : [ ],
* url protocol: https,
* Host: API_END_POINT,
* Port: PORT,
* Path: openntes/v1/ping

### response
* Response type : int64
* Response value : Current Block Number


### Example code
**Dotnet**

```
var client = new HttpClient();
var request = new HttpRequestMessage(HttpMethod.Get, "API_ENDPOOINT/FUNCTION_PATH");
request.Headers.Add("Authorization", "Bearer Access_Token");
var content = new StringContent("", null, "text/plain");
request.Content = content;
var response = await client.SendAsync(request);
response.EnsureSuccessStatusCode();
Console.WriteLine(await response.Content.ReadAsStringAsync());

```

**NodeJS**

```
axios({
  method: 'get',
url: 'API_ENDPOINT/FUCTION_PATH',
headers: {'Authorization': 'Bearer Access_Token'},
});

```