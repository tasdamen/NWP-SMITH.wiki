Running 10 concurrent client with the following code:

***

`static void Main(string[] args)`
        `{`
            `Stopwatch sp = new Stopwatch();`
            `sp.Start();`
            `Parallel.For(1, 1000,  new ParallelOptions()`
            `{`
                 `MaxDegreeOfParallelism = 10`
            `}, index =>`
            `{`
                `Console.WriteLine(string.Format("Iteration {0} and Thread {1} ", index, System.Threading.Thread.CurrentThread.ManagedThreadId));`
                `for (int i = 0; i < 10; i++)`
                `{`
                    `Console.WriteLine(string.Format("Iteration {0} and request {1} ", index, i));`
                    `WebRequest request = WebRequest.CreateHttp("http://adm-newpapi:9000/api/Product/8");`
                    `WebResponse response = request.GetResponse();`
                    `response.Dispose();`
                `}`
            `}`
            `);`
            `sp.Stop();`
            `Console.WriteLine("Completed in:" + sp.ElapsedMilliseconds);`
        `}`

***

Does the following:
+ Creates 10 threads to make the request for a specific product
+ The service return HTTP Status 200 (to ensure no caching is enabled on the server side)
+ 10 Instances (Processes) run side by side
+ This runs on a local laptop with 4 core (8 Logical processors) and 16GB of memory

Results:
The API Service continue to run using less than 1% of CPU and < 15MB of memory