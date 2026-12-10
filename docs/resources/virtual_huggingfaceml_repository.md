---
subcategory: "Virtual Repositories"
---
# Artifactory Virtual Hugging Face ML Repository Resource

Creates a virtual Hugging Face ML repository that aggregates local and remote Hugging Face ML repositories.

Official documentation can be found [here](https://docs.jfrog.com/artifactory/docs/hugging-face-repositories).

~> **Note:** Virtual Hugging Face repositories only support resolving models via `snapshot_download`. Symbolic revisions (e.g. `main`) and the recursive `tree` API are not supported by Artifactory, so recent `huggingface_hub` clients (`>= 1.22.0`) cannot resolve through a virtual repository. Use `huggingface_hub` `<= 0.34.4`, pass an explicit commit SHA, or point the client at the remote repository instead. All members must use the new Machine Learning repository layout.

## Example Usage

```hcl
resource "artifactory_local_huggingfaceml_repository" "huggingfaceml-local" {
  key = "huggingfaceml-local"
}

resource "artifactory_remote_huggingfaceml_repository" "huggingfaceml-remote" {
  key = "huggingfaceml-remote"
}

resource "artifactory_virtual_huggingfaceml_repository" "my-virtual-huggingfaceml" {
  key          = "my-virtual-huggingfaceml"
  repositories = [
    artifactory_local_huggingfaceml_repository.huggingfaceml-local.key,
    artifactory_remote_huggingfaceml_repository.huggingfaceml-remote.key
  ]
  description  = "Virtual Hugging Face ML repository aggregating local and remote"
  notes        = "Internal repository"
}
```

## Argument Reference

Arguments have a one to one mapping with the [JFrog API](https://www.jfrog.com/confluence/display/RTF/Repository+Configuration+JSON).

The following arguments are supported, along with the [common list of arguments for the virtual repositories](virtual.md):

* `key` - (Required) A mandatory identifier for the repository that must be unique. It cannot begin with a number or
  contain spaces or special characters.
* `repositories` - (Optional) The effective list of actual repositories included in this virtual repository.
* `description` - (Optional)
* `notes` - (Optional)
* `repo_layout_ref` - (Optional, Default: `simple-default`) Repository layout key for the virtual repository.

## Import

Virtual repositories can be imported using their name, e.g.

```
$ terraform import artifactory_virtual_huggingfaceml_repository.my-virtual-huggingfaceml my-virtual-huggingfaceml
```
