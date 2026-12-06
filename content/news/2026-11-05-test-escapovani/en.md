---
title: "TEST: Escaping <b>tags</b> & “quotes”"
excerpt: "The title, badge and excerpt contain <, >, & and quotes – they must be shown as text, not as HTML: <i>this is not italics</i>."
badge: "Test <b>"
---

The body contains raw HTML that must be neither executed nor rendered:

<script>alert('test')</script>

<b>This text must not be bold.</b>

And in code: `<script>`.
