Welcome to the Blog wiki!

```c#
String url = string.Format("{0}{1}", GeetestLib.apiUrl, GeetestLib.validateUrl);
            using (var httpClient = new HttpClient())
            using(var httpContent = new StringContent(data, Encoding.UTF8,  "application/x-www-form-urlencoded"))
            {
                //httpContent.Headers.Add("Content-Type", "application/x-www-form-urlencoded");
                var response = httpClient.PostAsync(url, httpContent).Result;
                string retString = response.Content.ReadAsStringAsync().Result;

                return retString;
            }
```