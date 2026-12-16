# abc-gitops

Which version of Memos should be running for ABC, a made-up company used to rehearse a delivery
pipeline. One small file holds the image version; a script on the laptop reads it every two
minutes and runs that version. 
`memos-version` holds one line: the image tag to run, which is the full commit id of
`abc-memos` that the image was built from (`ghcr.io/ranaidrees/abc-memos:<tag>`). To deploy a
new version, or to roll back, change that line and push.
