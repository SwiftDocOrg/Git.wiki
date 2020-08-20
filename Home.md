# Types

  - [Credentials](./Credentials)
  - [Error](./Error):​
    A libgit error.
  - [Message](./Message)
  - [Object](./Object):​
    A blob, commit, tree, or tag annotation.
  - [Object.ID](./Object_ID):​
    An object ID.
  - [Blob](./Blob):​
    A file revision object.
  - [Commit](./Commit):​
    A commit object.
  - [Tree](./Tree):​
    A tree (directory listing) object.
  - [Tree.Entry](./Tree_Entry):​
    A tree entry.
  - [Reference](./Reference):​
    A branch, note, or tag.
  - [Reference.Format](./Reference_Format):​
    Normalization options for reference lookup.
  - [Branch](./Branch):​
    A named reference to a commit.
  - [Note](./Note):​
    A note attached to a commit.
  - [Tag](./Tag):​
    A named reference to an object or another reference.
  - [Tag.Annotation](./Tag_Annotation):​
    A tag annotation.
  - [Remote](./Remote)
  - [Remote.Fetch](./Remote_Fetch)
  - [Remote.Fetch.TagFollowing](./Remote_Fetch_TagFollowing)
  - [Remote.Fetch.Configuration](./Remote_Fetch_Configuration)
  - [Repository](./Repository)
  - [Repository.Attributes](./Repository_Attributes)
  - [Repository.Attributes.Value](./Repository_Attributes_Value)
  - [Repository.Checkout](./Repository_Checkout)
  - [Repository.Checkout.Strategy](./Repository_Checkout_Strategy)
  - [Repository.Checkout.ConflictResolution](./Repository_Checkout_ConflictResolution)
  - [Repository.Checkout.Configuration](./Repository_Checkout_Configuration)
  - [Repository.Clone](./Repository_Clone)
  - [Repository.Clone.Local](./Repository_Clone_Local)
  - [Repository.Clone.Configuration](./Repository_Clone_Configuration)
  - [Repository.Head](./Repository_Head):​
    The repository `HEAD` reference.
  - [Repository.Index](./Repository_Index):​
    A repository index.
  - [Repository.Index.Stage](./Repository_Index_Stage)
  - [Repository.Index.Entry](./Repository_Index_Entry):​
    An entry in the index.
  - [RevisionSortingOptions](./RevisionSortingOptions):​
    Options for the order of the sequence returned by
    `Repository.revisions(with:​)`.
  - [Signature](./Signature):​
    An action signature (e.g. for committers, taggers, etc).

# Protocols

  - [RevisionWalker](./RevisionWalker):​
    An interface for configuring which revisions are returned by
    `Repository.revisions(with:​)`.
