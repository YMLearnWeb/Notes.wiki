IOS History Back: Safari's Back/Forward cache issue
 add js below:
    // Safari's Back/Forward cache issue
    $(window).bind("pageshow", function (event) {
        if (event.originalEvent.persisted) {
            window.location.reload()
        }
    });
