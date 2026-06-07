package fr.anticheat.module;

import fr.anticheat.OptiShieldPlugin;

/**
 * Classe de base pour tous les modules.
 * Un module n'enregistre ses ressources (listeners, taches, paquets)
 * QUE lorsqu'il est active -> aucun cout si desactive dans la config.
 */
public abstract class Module {

    protected final OptiShieldPlugin plugin;
    private boolean enabled = false;

    protected Module(OptiShieldPlugin plugin) {
        this.plugin = plugin;
    }

    /** Nom de la section de config (ex: "anti-minimap"). */
    public abstract String configKey();

    /** Appele a l'activation : enregistre listeners/taches/paquets. */
    protected abstract void onEnable();

    /** Appele a la desactivation : libere tout ce qui a ete enregistre. */
    protected abstract void onDisable();

    public final boolean isEnabled() {
        return enabled;
    }

    /** Active le module en lisant la config. Idempotent. */
    public final void enable() {
        if (enabled) return;
        if (!plugin.getConfig().getBoolean(configKey() + ".enabled", false)) {
            return;
        }
        try {
            onEnable();
            enabled = true;
            plugin.getLogger().info("Module active : " + configKey());
        } catch (Throwable t) {
            plugin.getLogger().severe("Echec d'activation du module " + configKey() + " : " + t.getMessage());
            t.printStackTrace();
        }
    }

    /** Desactive proprement le module. Idempotent. */
    public final void disable() {
        if (!enabled) return;
        try {
            onDisable();
        } catch (Throwable t) {
            plugin.getLogger().warning("Erreur a la desactivation de " + configKey() + " : " + t.getMessage());
        } finally {
            enabled = false;
        }
    }
}
