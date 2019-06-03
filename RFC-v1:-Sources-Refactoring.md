# RFC v1: Sources Refactoring

## Objective

Refactor the `parts.source` configuration schema to improve handling and maintainability of source-related configuration options, particularly as we continue to add new source-dependent features, e.g. GPG signature checking.

## Challenges

* Must retain full compatibility with existing schema (see below)
* Implications of `source` as grammar strings
* Extensible option sets for yet-unknowng future configuration options, e.g.:
  * GPG handling
  * Multiple sources per part - consider archive + patch(es)
* Minimize nesting schemas
* Transitioning schema (ideally we do configuration enforcement in the schema rather than at runtime)
* Cannot uprev json schema version (?)

## Schema

### Relevant Existing Schema

As documented on [docs.snapcraft.io](https://docs.snapcraft.io/snapcraft-parts-metadata), the [relevant source configuration schema](https://github.com/snapcore/snapcraft/blob/master/schema/snapcraft.json#L603):

```json
"source": {
    "$ref": "#/definitions/grammar-string"
},
"source-checksum": {
    "type": "string",
    "default": ""
},
"source-branch": {
    "type": "string", 
    "default": ""
},
"source-commit": {
    "type": "string",
    "default": ""
},
"source-depth": {
    "type": "integer",
    "default": 0
},
"source-subdir": {
    "type": "string",
    "default": ""
},
"source-tag": {
    "type": "string",
    "default": ""
},
"source-type": {
    "type": "string",
    "default": "",
    "enum": [
        "bzr",
        "git",
        "hg",
        "mercurial",
        "subversion",
        "svn",
        "tar",
        "zip",
        "deb",
        "rpm",
        "7z",
        "local"
    ]
},
```

Supported source types:

* 7z
* bzr
* deb
* git
* hg
* local
* mercurial
* rpm
* subversion
* svn
* tar
* zip

### Notable Examples

Source grammar usage for [postman](https://github.com/snapcrafters/postman/blob/master/snap/snapcraft.yaml#L23):

```yaml
parts:
  postman:
    after: [desktop-gtk2]
    plugin: dump
    source-type: tar
    source:
      - on amd64: https://dl.pstmn.io/download/latest/linux64
      - on i386: https://dl.pstmn.io/download/latest/linux32
    build-packages:
     - jshon
    ...
```

## Sources Classes

Base children:

* bazaar
* git
* local
* mercurial
* subversion

FileBase children:

* 7z
* deb
* rpm
* script
* snap
* tar
* zip

### Source Types

Currently supported types:

* 7z
* bzr
* deb
* git
* hg
* local
* mercurial
* rpm
* subversion
* svn
* tar
* zip

### Configuration Option Users

source-checksum:

* 7z
* deb
* ~~local (always directory?)~~
* rpm
* tar
* zip

source-branch:

* git
* mercurial
* subversion

source-commit:

* bazaar
* git
* mercurial
* subversion

source-depth:

* git

source-subdir:

* *all* (used in determination of build directory)

source-tag:

* bazaar
* git
* mercurial



```json
{
    "source": {
        "oneOf" : [
            "$ref": "#/definitions/grammar-string",
            {
                "properties": {
                    "archive-url":
                    {
                        "$ref": "#/definitions/grammar-string"
                    },
                    "archive-checksum":
                    {
                        "type": "string"
                    },
                    "archive-type":
                    {
                        "type": "string",
                        "enum": ["7z", "deb", "rpm", "tar", "zip"]
                    }
                },
                "required": ["archive-url"]
            }, {
                "properties": {
                    "bazaar-url":
                    {
                        "$ref": "#/definitions/grammar-string"
                    },
                    "bazaar-revision":
                    {
                        "type": "string"
                    },
                    "bazaar-tag":
                    {
                        "type": "string"
                    }
                },
                "oneOf": [
                    {"required": ["bazaar-url", "bazaar-revision"]},
                    {"required": ["bazaar-url", "bazaar-tag"]}
                ]
            }, {
                "properties": {
                    "git-url":
                    {
                        "$ref": "#/definitions/grammar-string"
                    },
                    "git-branch":
                    {
                        "type": "string"
                    },
                    "git-revision":
                    {
                        "type": "string"
                    },
                    "git-tag":
                    {
                        "type": "string"
                    },
                    "git-clone-option-shallow":
                    {
                        "type": "boolean"
                    }
                },
                "oneOf": [
                    {"required": ["git-url", "git-revision"]},
                    {"required": ["git-url", "git-tag"]}
                ]
            }, {
                "properties": {
                    "mercurial-url":
                    {
                        "$ref": "#/definitions/grammar-string"
                    },
                    "mercurial-branch":
                    {
                        "type": "string"
                    },
                    "mercurial-revision":
                    {
                        "type": "string"
                    },
                    "mercurial-tag":
                    {
                        "type": "string"
                    }
                },
                "oneOf": [
                    {"required": ["mercurial-url", "mercurial-branch"]},
                    {"required": ["mercurial-url", "mercurial-revision"]},
                    {"required": ["mercurial-url", "mercurial-tag"]}
                ]
            },
            {
                "properties": {
                    "subversion-url":
                    {
                        "$ref": "#/definitions/grammar-string"
                    },
                    "subversion-branch":
                    {
                        "type": "string"
                    },
                    "subversion-revision":
                    {
                        "type": "string"
                    }
                },
                "oneOf": [
                    {"required": ["subversion-url", "subversion-branch"]},
                    {"required": ["subversion-url", "subversion-revision"]}
                ]
            }
        ]
}
```

## Proposal Option 1: *\<source-type\>*-key _**with nesting**_

1. Combine archive (*file?*) types: 7z, deb, rpm, tar, zip
1. Create keys specific to various types
1. Leave source-subdir as-is
1. Nest new schema under `parts.<part>.source`, as an alternative to the existing grammar-string for backwards-compatibility.
1. Define 'source' url to imply local (relative) paths and eliminate "local" option
1. Replace git "depth" option and just add a shallow clone boolean option (is depth every >1?)

### Relevant JSON Schema

```json
{
    "source": {
        "oneOf" : [
            "$ref": "#/definitions/grammar-string",
            {
                "properties": {
                    "archive-url":
                    {
                        "$ref": "#/definitions/grammar-string"
                    },
                    "archive-checksum":
                    {
                        "type": "string"
                    },
                    "archive-type":
                    {
                        "type": "string",
                        "enum": ["7z", "deb", "rpm", "tar", "zip"]
                    }
                },
                "required": ["archive-url"]
            }, {
                "properties": {
                    "bazaar-url":
                    {
                        "$ref": "#/definitions/grammar-string"
                    },
                    "bazaar-revision":
                    {
                        "type": "string"
                    },
                    "bazaar-tag":
                    {
                        "type": "string"
                    }
                },
                "oneOf": [
                    {"required": ["bazaar-url", "bazaar-revision"]},
                    {"required": ["bazaar-url", "bazaar-tag"]}
                ]
            }, {
                "properties": {
                    "git-url":
                    {
                        "$ref": "#/definitions/grammar-string"
                    },
                    "git-branch":
                    {
                        "type": "string"
                    },
                    "git-revision":
                    {
                        "type": "string"
                    },
                    "git-tag":
                    {
                        "type": "string"
                    },
                    "git-clone-option-shallow":
                    {
                        "type": "boolean"
                    }
                },
                "oneOf": [
                    {"required": ["git-url", "git-revision"]},
                    {"required": ["git-url", "git-tag"]}
                ]
            }, {
                "properties": {
                    "mercurial-url":
                    {
                        "$ref": "#/definitions/grammar-string"
                    },
                    "mercurial-branch":
                    {
                        "type": "string"
                    },
                    "mercurial-revision":
                    {
                        "type": "string"
                    },
                    "mercurial-tag":
                    {
                        "type": "string"
                    }
                },
                "oneOf": [
                    {"required": ["mercurial-url", "mercurial-branch"]},
                    {"required": ["mercurial-url", "mercurial-revision"]},
                    {"required": ["mercurial-url", "mercurial-tag"]}
                ]
            },
            {
                "properties": {
                    "subversion-url":
                    {
                        "$ref": "#/definitions/grammar-string"
                    },
                    "subversion-branch":
                    {
                        "type": "string"
                    },
                    "subversion-revision":
                    {
                        "type": "string"
                    }
                },
                "oneOf": [
                    {"required": ["subversion-url", "subversion-branch"]},
                    {"required": ["subversion-url", "subversion-revision"]}
                ]
            }
        ]
}
```

#### archive-checksum notes

value: *\<algorithm\>/\<digest\>*

behavior if unspecified: no checksumming

#### archive-type notes

value: [7z | deb | rpm | tar | zip]

behavior if unspecified: inferred type (by file extension, etc.)


## Proposal Option 2: *\<source-type\>*-key _**without nesting**_

1. Combine archive (*file?*) types: 7z, deb, rpm, tar, zip
1. Create keys specific to various types
1. Leave source as-is
1. Leave source-subdir as-is
1. Define 'source' url to imply local (relative) paths and eliminate "local" option
1. Replace git "depth" option and just add a shallow clone boolean option (is depth every >1?)

### Relevant JSON Schema


```json

"parts": {
    "type": "object",
    ...
    "properties": {
        ...
        "source": {
            "$ref": "#/definitions/grammar-string"
        },
        "source-type": {
            "type": "string",
            "default": "",
            "enum": [
                "archive",
                "archive:7z",
                "archive:deb",
                "archive:rpm",
                "archive:tar",
                "archive:zip",
                "archive:tar",
                "bzr",
                "mercurial",
                "subversion",
                "git",
// START deprecated
                "hg",
                "svn",
                "tar",
                "zip",
                "deb",
                "rpm",
                "7z",
                "local"
//END deprecated
            ]
        },
        "source":
        {
            "$ref": "#/definitions/grammar-string"
        },
        "archive-checksum":
        {
            "type": "string"
        },
        "archive-type":
        {
            "type": "string",
            "enum": ["7z", "deb", "rpm", "tar", "zip"]
        },
        "bazaar-revision":
        {
            "type": "string"
        },
        "bazaar-tag":
        {
            "type": "string"
        },
        "git-branch":
        {
            "type": "string"
        },
        "git-protocol":
        {
            "enum": ["git", "http", "https", "ssh"]
        },
        "git-revision":
        {
            "type": "string"
        },
        "git-tag":
        {
            "type": "string"
        },
        "git-clone-option-shallow":
        {
            "type": "boolean"
        },
        "mercurial-branch":
        {
            "type": "string"
        },
        "mercurial-revision":
        {
            "type": "string"
        },
        "mercurial-tag":
        {
            "type": "string"
        },
        "subversion-branch":
        {
            "type": "string"
        },
        "subversion-revision":
        {
            "type": "string"
        },
// START deprecated
        "source-checksum": {
            "type": "string",
            "default": ""
        },
        "source-branch": {
            "type": "string", 
            "default": ""
        },
        "source-commit": {
            "type": "string",
            "default": ""
        },
        "source-depth": {
            "type": "integer",
            "default": 0
        },
        "source-subdir": {
            "type": "string",
            "default": ""
        },
        "source-tag": {
            "type": "string",
            "default": ""
        },
//END deprecated
        ...
}
```

#### archive-checksum notes

value: *\<algorithm\>/\<digest\>*

behavior if unspecified: no checksumming

#### archive-type notes

value: [7z | deb | rpm | tar | zip]

behavior if unspecified: inferred type (by file extension, etc.)

## Various Notes

The use of tags as identifiers for source control may yield unreproducable builds.  This should be discouraged in favor of strict commit/revision identifier.

### Proposal: Transitioning Schema using Deprecation

It may be beneficial to use the schema to do enforcement for required configuration sets rather than relying on the snapcraft code.  However, when updating the schema, there's a small challenge to do this without breaking existing configs.

* Checking using python code (best contextual information) vs. json schema (earliest)
* If using schema, maybe support deprecated schema (pass/fail) and current (pass/warn)?



# Experimental

## `not` what I expected

```
                    "oneOf": [
                        { "required": [ "plugin" ], "not": { "required": ["source", "source-branch", "source-checksum", "source-commit", "source-depth", "source-tag", "source-type"]} },
                        { "required": [ "plugin", "source", "source-branch", "source-type" ], "not": { "required": ["source-commit", "source-checksum", "source-tag"] } },
                        { "required": [ "plugin", "source", "source-checksum" ], "not": { "required": ["source-branch", "source-commit", "source-depth", "source-tag"] } },
                        { "required": [ "plugin", "source", "source-commit", "source-type" ], "not": { "required": ["source-branch", "source-checksum", "source-tag"] } },
                        { "required": [ "plugin", "source", "source-tag", "source-type" ], "not": { "required": ["source-branch", "source-checksum", "source-commit"] } }
                    ],
```

Fails with:
```
(snapcraft) ubuntu@snapcraft-dev:~/snapcraft$ snapcraft snap --destructive-mode
Using 'snap/snapcraft.yaml': Project assets will be searched for from the 'snap' directory.
Issues while validating snapcraft.yaml: The 'parts/patchelf' property does not match the required schema: OrderedDict([('plugin', 'autotools'), ('source', 'https://github.com/snapcore/patchelf'), ('source-type', 'git'), ('source-branch', '0.9+snapcraft'), ('build-packages', ['g++', 'make']), ('override-build', 'snapcraftctl build\nmake check\n')]) is valid under each of {'required': ['plugin', 'source', 'source-branch', 'source-type'], 'not': {'required': ['source-commit', 'source-checksum', 'source-tag']}}, {'required': ['plugin'], 'not': {'required': ['source', 'source-branch', 'source-checksum', 'source-commit', 'source-depth', 'source-tag', 'source-type']}}
```

## Making source-branch, source-checksum, source-commit, and source-tag mutually exclusive
```
                    "required": ["plugin"],
                    "allOf": [
                        { "not": { "required": [ "source-branch", "source-checksum" ] } },
                        { "not": { "required": [ "source-branch", "source-commit" ] } },
                        { "not": { "required": [ "source-branch", "source-tag" ] } },
                        { "not": { "required": [ "source-commit", "source-checksum" ] } },
                        { "not": { "required": [ "source-commit", "source-tag" ] } },
                        { "not": { "required": [ "source-tag", "source-checksum" ] } }
                    ],
```

Success?

## THE LOGIC

```
# no-source
(!source && !source-branch && !source-checksum && !source-commit && !source-depth && !source-tag && !source-type) ||

# archive
# - with or without checksum
# - with or without specified type - if without, auto-detected
(source && !source-branch && !source-commit && !source-depth && !source-tag && !source-type) ||

# local (directory)
(source && !source-branch && !source-checksum && !source-commit && !source-depth && !source-tag && source-type == local) ||

# git-branch
# - with or without source-depth
(source && source-branch && !source-checksum && !source-commit && !source-tag && source-type == git) ||

# git-commit
# - with or without source-depth
(source && !source-branch && !source-checksum && source-commit && !source-tag && source-type == git) ||

# git-head
# - with or without source-depth
(source && !source-branch && !source-checksum && !source-commit && !source-tag && source-type == git) ||

# git-tag
# - with or without source-depth
(source && !source-branch && !source-checksum && source-commit && !source-tag && source-type == git) ||

# bzr-head
(source && !source-branch && !source-checksum && !source-commit && !source-depth && !source-tag && source-type == bzr) ||

# bzr-revision
(source && !source-branch && !source-checksum && source-commit && !source-depth && !source-tag && source-type == bzr) ||

# bzr-tag
(source && !source-branch && !source-checksum && !source-commit && !source-depth && source-tag && source-type == bzr) ||

# mercurial-branch
(source && source-branch && !source-checksum && !source-commit && !source-depth && !source-tag && (source-type == mercurial || source-type == hg)) ||

# mercurial-head
(source && !source-branch && !source-checksum && !source-commit && !source-depth && !source-tag && (source-type == mercurial || source-type == hg)) ||

# mercurial-revision
(source && !source-branch && !source-checksum && source-commit && !source-depth && !source-tag && (source-type == mercurial || source-type == hg)) ||

# mercurial-tag
(source && !source-branch && !source-checksum && !source-commit && !source-depth && source-tag && (source-type == mercurial || source-type == hg)) ||

# subversion-branch
(source && source-branch && !source-checksum && !source-commit && !source-depth && !source-tag && (source-type == subversion || source-type == svn)) ||

# subversion-head
(source && !source-branch && !source-checksum && !source-commit && !source-depth && !source-tag && (source-type == subversion || source-type == svn)) ||

# subversion-revision
(source && !source-branch && !source-checksum && source-commit && !source-depth && !source-tag && (source-type == subversion || source-type == svn))
```

implied:
* source-subdir is OK for any source type
* local is only for directories

## Multiple Schema Declarations

By application of 'additionalProperties' being false, using `oneOf` we can define multiple schemas and remove the !nots.
```
# no-source
"properties": {}

# archive
source
source-checksum
source-subdir
source-type is enum ["7z", "deb", "rpm", "tar", "zip]

# local (directory)
source
source-subdir
source-type == "local"

# git-branch
source
source-branch
source-type == "git"

# git-commit
source
source-commit
source-type == "git"

# git-head
source
source-type == "git"

# git-tag
source
source-tag
source-type == "git"

# bzr-head
source
source-type == "bzr"

# bzr-revision
source
source-commit
source-type == "bzr"

# bzr-tag
source
source-tag
source-type == "bzr"

# mercurial-branch
source
source-branch
source-type is enum ["mercurial", "hg"]

# mercurial-head
source
source-type is enum ["mercurial", "hg"]

# mercurial-revision
source
source-commit
source-type is enum ["mercurial", "hg"]

# mercurial-tag
source
source-tag
source-type is enum ["mercurial", "hg"]

# subversion-branch
source
source-branch
source-type is enum ["subversion", "svn"]

# subversion-head
source
source-type is enum ["subversion", "svn"]

# subversion-revision
source
source-commit
source-type is enum ["subversion", "svn"]
```

## Source Detection

```
def _get_source_type_from_uri(source, ignore_errors=False):  # noqa: C901
    for extension in ["zip", "deb", "rpm", "7z", "snap"]:
        if source.endswith(".{}".format(extension)):
            return extension
    source_type = ""
    if source.startswith("bzr:") or source.startswith("lp:"):
        source_type = "bzr"
    elif (
        source.startswith("git:")
        or source.startswith("git@")
        or source.endswith(".git")
    ):
        source_type = "git"
    elif source.startswith("svn:"):
        source_type = "subversion"
    elif _tar_type_regex.match(source):
        source_type = "tar"
    elif os.path.isdir(source):
        source_type = "local"
    elif not ignore_errors:
        raise errors.SnapcraftSourceUnhandledError(source)
```