Non-detailed wiki

Entrypoint:
```
"attachmentsapi:attachments": [
   "my.mod.ExampleAttachments"
]
```

`ExampleAttachments.java`
```
public class ExampleAttachments implements AttachmentInitializer {
    public static AttachmentIdentifier exampleId = AttachmentIdentifier.of("example, "example");
    public static AttachmentIdentifier syncedId = AttachmentIdentifier.of("example, "synced");

    public static Attachment<Boolean> example;
    public static SyncedAttachment<String> syncedExample;

    /* 
       For unsynced (client or server side exclusive attachments) specify:
       AttachmentIdentifier 
       Target class name (Through MappingResolver, preferably)
       Data object class (e.g. Boolean.class, String.class, CustomModData.class)
       Default value (e.g. false, "default", new CustomModData())
    */
    @Override
    public void declareAttachments(AttachmentDeclarer declarer) {
        declarer.declareAttachment(exampleId, FabricLoader.getInstance().getMappingResolver().mapClassName("intermediary", "net.minecraft.class_1309"), Boolean.class, false);
        declarer.declareAttachment(syncedId, FabricLoader.getInstance().getMappingResolver().mapClassName("intermediary", "net.minecraft.class_1309"), String.class, "deafult");
    }

    @Override
    public void registerAttachments(AttachmentRegistrar registrar) {
        example = registrar.registerAttachment(exampleId);
    }

    /*
       When registering synced you have to pass a reader and a writer for the packets.
       Optionally you can then register readers and writers for the nbt
    */
    @Override
    public void registerSyncedAttachments(SyncedAttachmentRegistrar syncedAttachmentRegistrar) {
        syncedExample = syncedAttachmentRegistrar.registerSyncedAttachment(syncedId,
                PacketByteBuf::writeString,
                PacketByteBuf::readString);
        syncedExample.registerNBTSerializers(
                (nbt, value) -> {
                    nbt.put("test", NbtString.of(value));
                },
                (nbt) -> {
                    return nbt.getString("test");
                });
    }
}
```


How to use it:
```
// To set, pass instance of the targeted class and the value
ExampleAttachments.syncedExample.set(entity, "this is the attached string!");

// To get, pass instance of the targeted class
String data = ExampleAttachments.syncedExample.get(entity);

// To sync from client -> server (must also set it)
ExampleAttachments.syncedExample.syncFromClient(entity, "this was set from client!");

// To sync from server -> client (must also set it)
ExampleAttachments.syncedExample.syncFromServer(serverPlayerEntity, entity, "this was set from server!");
```