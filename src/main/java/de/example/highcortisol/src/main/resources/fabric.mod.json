package de.example.highcortisol;

import com.mojang.brigadier.builder.LiteralArgumentBuilder;
import net.fabricmc.api.ClientModInitializer;
import net.fabricmc.fabric.api.client.command.v2.ClientCommandManager;
import net.fabricmc.fabric.api.client.command.v2.ClientCommandRegistrationCallback;
import net.fabricmc.fabric.api.client.command.v2.FabricClientCommandSource;
import net.fabricmc.loader.api.FabricLoader;
import net.minecraft.Util;
import net.minecraft.network.chat.Component;

import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;

public class HighCortisolClient implements ClientModInitializer {
    private static final String DEFAULT_URL = "https://www.youtube.com/results?search_query=relaxing+video";

    @Override
    public void onInitializeClient() {
        ClientCommandRegistrationCallback.EVENT.register((dispatcher, registryAccess) -> {
            dispatcher.register(build("HighCortisol"));
            dispatcher.register(build("highcortisol"));
        });
    }

    private static LiteralArgumentBuilder<FabricClientCommandSource> build(String name) {
        return ClientCommandManager.literal(name).executes(ctx -> {
            ctx.getSource().sendFeedback(Component.literal("Tief durchatmen. Dein Video startet gleich..."));
            Util.getPlatform().openUri(loadUrl());
            return 1;
        });
    }

    private static String loadUrl() {
        Path file = FabricLoader.getInstance().getConfigDir().resolve("highcortisol.txt");
        try {
            if (!Files.exists(file)) {
                Files.writeString(file, DEFAULT_URL, StandardCharsets.UTF_8);
                return DEFAULT_URL;
            }
            String url = Files.readString(file, StandardCharsets.UTF_8).trim();
            return url.isEmpty() ? DEFAULT_URL : url;
        } catch (IOException e) {
            return DEFAULT_URL;
        }
    }
}
