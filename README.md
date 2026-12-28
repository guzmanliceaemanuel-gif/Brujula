# Brujulapackage com.tumod.buscador;

import net.minecraft.client.Minecraft;
import net.minecraft.client.gui.GuiGraphics;
import net.minecraft.client.gui.components.Button;
import net.minecraft.client.gui.screens.Screen;
import net.minecraft.core.registries.Registries;
import net.minecraft.network.chat.Component;
import net.minecraft.resources.ResourceLocation;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class CompassScreen extends Screen {
    private List<ResourceLocation> structures = new ArrayList<>();
    private int page = 0;
    private static final int PER_PAGE = 8;

    public CompassScreen() {
        super(Component.literal("Buscar estructura"));
    }

    @Override
    protected void init() {
        // Lee TODAS las estructuras registradas, de todos los mods
        if (Minecraft.getInstance().level != null) {
            structures = new ArrayList<>(
                Minecraft.getInstance().level.registryAccess()
                    .registryOrThrow(Registries.STRUCTURE).keySet()
            );
            structures.sort(Comparator.comparing(ResourceLocation::toString));
        }
        buildButtons();
    }

    private void buildButtons() {
        this.clearWidgets();
        int x = this.width / 2 - 110;
        int y = this.height / 2 - 90;
        int start = page * PER_PAGE;

        for (int i = 0; i < PER_PAGE && start + i < structures.size(); i++) {
            ResourceLocation id = structures.get(start + i);
            this.addRenderableWidget(Button.builder(
                Component.literal(id.toString()),
                btn -> {
                    ModNetwork.sendToServer(id.toString());
                    this.onClose();
                })
                .bounds(x, y + i * 24, 220, 20)
                .build());
        }

        int maxPage = Math.max(0, (structures.size() - 1) / PER_PAGE);

        this.addRenderableWidget(Button.builder(Component.literal("< Anterior"),
            btn -> { if (page > 0) { page--; buildButtons(); } })
            .bounds(x, y + PER_PAGE * 24 + 6, 108, 20).build());

        this.addRenderableWidget(Button.builder(Component.literal("Siguiente >"),
            btn -> { if (page < maxPage) { page++; buildButtons(); } })
            .bounds(x + 112, y + PER_PAGE * 24 + 6, 108, 20).build());
    }

    @Override
    public void render(GuiGraphics graphics, int mouseX, int mouseY, float partial) {
        this.renderBackground(graphics);
        int maxPage = Math.max(0, (structures.size() - 1) / PER_PAGE);
        graphics.drawCenteredString(this.font,
            "§eBuscar y teletransportarse §7(" + structures.size() + " estructuras) Página " + (page + 1) + "/" + (maxPage + 1),
            this.width / 2, this.height / 2 - 110, 0xFFFFFF);
        super.render(graphics, mouseX, mouseY, partial);
    }

    @Override
    public boolean isPauseScreen() { return false; }
