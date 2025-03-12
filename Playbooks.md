# Introduction

Here's a collection of playbooks when you meet with errors

# LAN-XI monitor no data

Alerts should ring

1. ping the module for it's state

  ```bash
  curl -s http://169.254.61.199/rest/rec/module/info | jq '.moduleState'
  RecorderStreaming
  ```
