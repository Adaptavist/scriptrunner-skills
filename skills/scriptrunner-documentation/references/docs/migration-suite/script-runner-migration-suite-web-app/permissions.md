# Permissions

- Platform: migration-suite
- Space: SMS
- Hierarchy: ScriptRunner Migration Suite Web App
- Doc ID: doc-sms-898e4488-0d6c-4ed5-8584-3ebdf1f5ad18-cb8a9eb6a4ae8c7a
- Source: https://docs.adaptavist.com/sms/latest/scriptrunner-migration-suite-web-app/permissions

Learn how permissions control access to your organisation, projects, and chats, and how to configure them for your team.

## Organisation

Tip: Review documentation for [Switch Between Organisations](https://docs.adaptavist.com/sms/latest/scriptrunner-migration-suite-web-app/projects/switch-between-organisations) and [Add or Remove User to Organization](https://docs.adaptavist.com/sms/latest/scriptrunner-migration-suite-web-app/projects/add-or-remove-user-to-organization).

### Admins

Every organisation has an admin. The first person who signs into an organization is the admin. Admins have automatic access to all projects within the organization and cannot be removed or demoted from projects, unless a project is turned to private.

### Visibility

Admins can view all projects in the organisation, except private projects.

## Projects

Tip: Review [Projects](projects.md) documentation.

### Admins

Project owners are admins in their project. Project owners cannot be removed or demoted, and only the project owner can turn a project private.

Project ownership can be transferred by the owner and only to people who already have access to the project. To transfer ownership to a private project, the project must be shared first.

### Visibility

Projects have three options for visibility:

-   Private: Only the owner can see the project.
-   Organisation: The admin can pick editor or viewer for the entire organisation (except for admins) at once.
-   Specific people: You can pick viewer, editor, or admin for each user.

## Chats

Tip: Review [ScriptRunner Migration Agent](script-runner-migration-agent.md) documentation.

### Chat owners

Only chat owners, as in the person who started the chat, can continue a chat, rename, stop, or move the chat.

### Visibility

Chats have two visibility options:

-   Private: Only the owner can see it.
    
-   Project: Follows project sharing settings. If a user is a member of the project, they can see chats that are not set to private. Chats that are shared can be deleted by project admins.
    

Conversion chats are always shared and cannot be private.

### Chat owners who are moved from a project or organisation

If a user's access to a project or organisation is removed, shared chats including conversion tasks, remain the project. The owner will lose access to the chat if they are removed from the project or organisation it is contained in.

Other users can still view the chat, but they cannot continue it.

Project admins can delete these chats.

Private chats will be removed from the project or organisation, and the chat owner can still see them.
