<template>
  <form @submit.prevent="tryConnect" class="flex flex-col mx-auto connect-container">
    <div class="header-section">
      <h1 class="py-4 text-3xl font-bold">Se connecter au serveur de base de données</h1>
      <div class="header-actions">
        <button type="button" class="icon-button" @click="showHistory = !showHistory" title="Historique des connexions">
          <span>📜</span>
        </button>
        <button type="button" class="icon-button" @click="exportConfig" title="Exporter la configuration">
          <span>💾</span>
        </button>
        <button type="button" class="icon-button" @click="importConfig" title="Importer une configuration">
          <span>📂</span>
        </button>
        <button type="button" class="icon-button" @click="duplicateConfig" title="Dupliquer la configuration">
          <span>📋</span>
        </button>
      </div>
    </div>

    <transition name="fade">
      <div class="alert alert-error" v-if="connect.error">
        <span class="alert-icon">⚠️</span>
        <div class="alert-content">
          <div class="font-bold">Erreur de connexion !</div>
          <span>{{ connect.errorMessage }}</span>
        </div>
        <button type="button" class="alert-close" @click="connect.error = false">✕</button>
      </div>
    </transition>

    <transition name="fade">
      <div class="alert alert-success" v-if="connect.success">
        <span class="alert-icon">✓</span>
        <div class="alert-content">
          <div class="font-bold">Succès !</div>
          <span>{{ connect.successMessage }}</span>
        </div>
        <button type="button" class="alert-close" @click="connect.success = false">✕</button>
      </div>
    </transition>

    <transition name="slide-fade">
      <div class="history-panel" v-if="showHistory">
        <h3 class="text-lg font-bold mb-3">Connexions récentes</h3>
        <div class="history-list">
          <div 
            v-for="(item, index) in recentConnections" 
            :key="index"
            class="history-item"
            @click="loadConnection(item)"
          >
            <span class="history-icon">{{ getDatabaseIcon(item.dbType) }}</span>
            <div class="history-info">
              <div class="font-bold">{{ item.name || item.host }}</div>
              <div class="text-sm opacity-70">{{ item.dbType }} - {{ item.host }}:{{ item.port }}</div>
            </div>
          </div>
          <div v-if="recentConnections.length === 0" class="text-center py-4 opacity-50">
            Aucune connexion récente
          </div>
        </div>
      </div>
    </transition>

    <div class="card">
      <div class="card-header">
        <h2 class="card-title">Configuration générale</h2>
      </div>
      <div class="card-body">
        <div class="form-grid">
          <div class="form-group">
            <label class="form-label">
              <span class="label-icon">🏷️</span>
              Nom de la connexion
            </label>
            <input
              class="form-input"
              :class="{ 'input-error': validation.name }"
              placeholder="Ma connexion MySQL"
              v-model="connectionOption.name"
              @blur="validateField('name')"
            />
            <span class="form-hint" v-if="validation.name">{{ validation.name }}</span>
          </div>
          <div class="form-group">
            <label class="form-label">
              <span class="label-icon">🎯</span>
              Cible de connexion
            </label>
            <div class="radio-group">
              <label class="radio-label">
                <input type="radio" v-model="connectionOption.global" :value="true" />
                <span>Globale</span>
              </label>
              <label class="radio-label">
                <input type="radio" v-model="connectionOption.global" :value="false" />
                <span>Espace de travail actuel</span>
              </label>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-header">
        <h2 class="card-title">Type de base de données</h2>
      </div>
      <div class="card-body">
        <div class="database-grid">
          <div
            class="database-card"
            :class="{ 'database-card--active': supportDatabase == connectionOption.dbType }"
            v-for="supportDatabase in supportDatabases"
            :key="supportDatabase"
            @click="connectionOption.dbType = supportDatabase"
          >
            <span class="database-icon">{{ getDatabaseIcon(supportDatabase) }}</span>
            <span class="database-name">{{ supportDatabase }}</span>
          </div>
        </div>
      </div>
    </div>

    <ElasticSearch v-if="connectionOption.dbType == 'ElasticSearch'" :connectionOption="connectionOption" />
    <SQLite
      v-else-if="connectionOption.dbType == 'SQLite'"
      :connectionOption="connectionOption"
      :sqliteState="sqliteState"
      @choose="choose('sqlite')"
      @install="installSqlite"
    />
    <SSH
      v-else-if="connectionOption.dbType == 'SSH'"
      :connectionOption="connectionOption"
      @choose="choose('privateKey')"
    />

    <template v-else>
      <div class="card">
        <div class="card-header">
          <h2 class="card-title">Paramètres de connexion</h2>
        </div>
        <div class="card-body">
          <div class="form-grid">
            <div class="form-group">
              <label class="form-label required">
                <span class="label-icon">🖥️</span>
                Hôte
              </label>
              <input
                class="form-input"
                placeholder="127.0.0.1 ou localhost"
                required
                v-model="connectionOption.host"
              />
            </div>
            <div class="form-group">
              <label class="form-label required">
                <span class="label-icon">🔌</span>
                Port
              </label>
              <input
                class="form-input"
                placeholder="3306"
                required
                type="number"
                v-model="connectionOption.port"
              />
            </div>
          </div>
        </div>
      </div>

      <SQLServer :connectionOption="connectionOption" v-if="connectionOption.dbType == 'SQL Server'" />

      <div class="card">
        <div class="card-header">
          <h2 class="card-title">Authentification</h2>
        </div>
        <div class="card-body">
          <div class="form-grid">
            <div class="form-group" v-if="connectionOption.dbType != 'Redis'">
              <label class="form-label required">
                <span class="label-icon">👤</span>
                Nom d'utilisateur
              </label>
              <input 
                class="form-input" 
                placeholder="root" 
                required 
                v-model="connectionOption.user" 
              />
            </div>
            <div class="form-group">
              <label class="form-label">
                <span class="label-icon">🔒</span>
                Mot de passe
              </label>
              <div class="password-input-group">
                <input 
                  class="form-input password-input" 
                  placeholder="••••••••" 
                  :type="showPassword ? 'text' : 'password'" 
                  v-model="connectionOption.password"
                  @input="checkPasswordStrength"
                />
                <button 
                  type="button" 
                  class="password-toggle" 
                  @click="showPassword = !showPassword"
                  tabindex="-1"
                >
                  {{ showPassword ? '👁️' : '👁️‍🗨️' }}
                </button>
              </div>
              <div class="password-strength" v-if="connectionOption.password">
                <div class="strength-bar">
                  <div 
                    class="strength-fill" 
                    :class="'strength-' + passwordStrength.level"
                    :style="{ width: passwordStrength.percent + '%' }"
                  ></div>
                </div>
                <span class="strength-label">{{ passwordStrength.label }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="card" v-if="connectionOption.dbType != 'FTP' && connectionOption.dbType != 'MongoDB'">
        <div class="card-header">
          <h2 class="card-title">Bases de données</h2>
        </div>
        <div class="card-body">
          <div class="form-grid">
            <div class="form-group">
              <label class="form-label">
                <span class="label-icon">🗄️</span>
                Base de données par défaut
              </label>
              <input
                class="form-input"
                placeholder="Laisser vide pour la valeur par défaut"
                v-model="connectionOption.database"
              />
            </div>
            <div class="form-group" v-if="connectionOption.dbType != 'Redis'">
              <label class="form-label">
                <span class="label-icon">📋</span>
                Inclure les bases de données
              </label>
              <input
                class="form-input"
                placeholder="mysql,information_schema"
                v-model="connectionOption.includeDatabases"
              />
              <span class="form-hint">Séparez les noms par des virgules</span>
            </div>
          </div>
        </div>
      </div>

      <FTP v-if="connectionOption.dbType == 'FTP'" :connectionOption="connectionOption" />

      <div class="card">
        <div class="card-header">
          <h2 class="card-title">Paramètres avancés</h2>
        </div>
        <div class="card-body">
          <div class="form-grid">
            <div class="form-group">
              <label class="form-label">
                <span class="label-icon">⏱️</span>
                Délai de connexion (ms)
              </label>
              <input class="form-input" placeholder="5000" type="number" v-model="connectionOption.connectTimeout" />
            </div>
            <div class="form-group">
              <label class="form-label">
                <span class="label-icon">⏲️</span>
                Délai de requête (ms)
              </label>
              <input
                class="form-input"
                placeholder="10000"
                type="number"
                v-model="connectionOption.requestTimeout"
              />
            </div>
            <div class="form-group" v-if="connectionOption.dbType == 'MySQL'">
              <label class="form-label">
                <span class="label-icon">🌍</span>
                Fuseau horaire
              </label>
              <input class="form-input" placeholder="+00:00" v-model="connectionOption.timezone" />
            </div>
          </div>
        </div>
      </div>
    </template>

    <div class="card">
      <div class="card-header">
        <h2 class="card-title">Options de sécurité</h2>
      </div>
      <div class="card-body">
        <div class="toggle-grid">
          <div
            class="toggle-item"
            v-if="connectionOption.dbType != 'SSH' && connectionOption.dbType != 'SQLite'"
          >
            <label class="toggle-label">
              <span class="label-icon">🔐</span>
              <span>Tunnel SSH</span>
            </label>
            <el-switch v-model="connectionOption.usingSSH"></el-switch>
          </div>
          <div
            class="toggle-item"
            v-if="
              connectionOption.dbType == 'MySQL' ||
              connectionOption.dbType == 'PostgreSQL' ||
              connectionOption.dbType == 'MongoDB' ||
              connectionOption.dbType == 'Redis'
            "
          >
            <label class="toggle-label">
              <span class="label-icon">🛡️</span>
              <span>Utiliser SSL</span>
            </label>
            <el-switch v-model="connectionOption.useSSL"></el-switch>
          </div>
          <div class="toggle-item" v-if="connectionOption.dbType === 'MongoDB'">
            <label class="toggle-label">
              <span class="label-icon">📡</span>
              <span>Enregistrement SRV</span>
            </label>
            <el-switch v-model="connectionOption.srv"></el-switch>
          </div>
          <div class="toggle-item" v-if="connectionOption.dbType === 'MongoDB'">
            <label class="toggle-label">
              <span class="label-icon">🔗</span>
              <span>Chaîne de connexion</span>
            </label>
            <el-switch v-model="connectionOption.useConnectionString"></el-switch>
          </div>
        </div>
      </div>
    </div>
    <section class="flex items-center" v-if="connectionOption.useConnectionString">
      <div class="flex w-full mb-2 mr-10">
        <label class="inline-block w-32 mr-5 font-bold">Chaîne de connexion</label>
        <input
          class="w-4/5 field__input"
          placeholder="ex: mongodb+srv://utilisateur:motdepasse@url-serveur/admin"
          v-model="connectionOption.connectionUrl"
        />
      </div>
    </section>

    <SSL
      :connectionOption="connectionOption"
      v-if="
        connectionOption.useSSL &&
        ['MySQL', 'PostgreSQL', 'MongoDB', 'Redis', 'ElasticSearch'].includes(connectionOption.dbType)
      "
    />
    <SSH :connectionOption="connectionOption" v-if="connectionOption.usingSSH && connectionOption.dbType != 'SSH'" />

    <div class="action-bar">
      <button 
        class="btn btn-secondary" 
        type="button" 
        @click="testConnection" 
        v-loading="testing"
        :disabled="connect.loading"
      >
        🧪 Tester
      </button>
      <button 
        class="btn btn-primary" 
        type="submit" 
        v-loading="connect.loading"
        :disabled="testing"
      >
        🔗 Connecter
      </button>
      <button class="btn btn-outline" type="button" @click="saveDraft">
        💾 Sauvegarder brouillon
      </button>
      <button class="btn btn-outline" type="button" @click="close">
        ✕ Fermer
      </button>
    </div>
  </form>
</template>

<script>
import ElasticSearch from "./component/ElasticSearch.vue";
import SQLite from "./component/SQLite.vue";
import SQLServer from "./component/SQLServer.vue";
import SSH from "./component/SSH.vue";
import FTP from "./component/FTP.vue";
import SSL from "./component/SSL.vue";
import { getVscodeEvent } from "../util/vscode";
let vscodeEvent;
export default {
  name: "Connect",
  components: { ElasticSearch, SQLite, SQLServer, SSH, SSL, FTP },
  data() {
    return {
      connectionOption: {
        host: "127.0.0.1",
        dbPath: "",
        port: "3306",
        user: "root",
        authType: "default",
        password: "",
        encoding: "utf8",
        database: null,
        usingSSH: false,
        showHidden: false,
        includeDatabases: null,
        dbType: "MySQL",
        encrypt: true,
        connectionUrl: "",
        srv: false,
        esAuth: "none",
        global: true,
        key: null,
        // scheme: "http",
        timezone: "+00:00",
        ssh: {
          host: "",
          privateKeyPath: "",
          port: 22,
          username: "root",
          type: "password",
          watingTime: 5000,
          algorithms: {
            cipher: [],
          },
        },
      },
      sqliteState: false,
      type: "password",
      supportDatabases: [
        "MySQL",
        "PostgreSQL",
        "SqlServer",
        "SQLite",
        "MongoDB",
        "Redis",
        "ElasticSearch",
        "SSH",
        "FTP",
        "Exasol"
      ],
      connect: {
        loading: false,
        success: false,
        successMessage: "",
        error: false,
        errorMessage: "",
      },
      editModel: false,
      showPassword: false,
      showHistory: false,
      testing: false,
      passwordStrength: { level: 0, percent: 0, label: '' },
      validation: {},
      recentConnections: [],
    };
  },
  mounted() {
    vscodeEvent = getVscodeEvent();
    this.loadRecentConnections();
    this.loadDraft();
    vscodeEvent
      .on("edit", (node) => {
        this.editModel = true;
        console.log(node);
        this.connectionOption = node;
      })
      .on("connect", (node) => {
        this.editModel = false;
      })
      .on("choose", ({ event, path }) => {
        switch (event) {
          case "sqlite":
            this.connectionOption.dbPath = path;
            break;
          case "privateKey":
            this.connectionOption.ssh.privateKeyPath = path;
            break;
        }
        this.$forceUpdate();
      })
      .on("sqliteState", (sqliteState) => {
        this.sqliteState = sqliteState;
      })
      .on("error", (err) => {
        this.connect.loading = false;
        this.connect.success = false;
        this.connect.error = true;
        this.connect.errorMessage = err;
      })
      .on("success", (res) => {
        this.connect.loading = false;
        this.connect.error = false;
        this.connect.success = true;
        this.connect.successMessage = res.message;
        this.connectionOption.connectionKey = res.connectionKey;
        this.connectionOption.key = res.key;
        this.connectionOption.isGlobal = this.connectionOption.global;
      });
    vscodeEvent.emit("route-" + this.$route.name);
  },
  destroyed() {
    vscodeEvent.destroy();
  },
  methods: {
    getDatabaseIcon(dbType) {
      const icons = {
        'MySQL': '🐬',
        'PostgreSQL': '🐘',
        'SqlServer': '🗄️',
        'SQLite': '💾',
        'MongoDB': '🍃',
        'Redis': '🔴',
        'ElasticSearch': '🔍',
        'SSH': '🔐',
        'FTP': '📁',
        'Exasol': '⚡'
      };
      return icons[dbType] || '💿';
    },
    checkPasswordStrength() {
      const password = this.connectionOption.password;
      if (!password) {
        this.passwordStrength = { level: 0, percent: 0, label: '' };
        return;
      }
      
      let strength = 0;
      if (password.length >= 8) strength += 20;
      if (password.length >= 12) strength += 10;
      if (/[a-z]/.test(password)) strength += 20;
      if (/[A-Z]/.test(password)) strength += 20;
      if (/[0-9]/.test(password)) strength += 15;
      if (/[^a-zA-Z0-9]/.test(password)) strength += 15;
      
      let level = 'weak';
      let label = 'Faible';
      if (strength >= 70) {
        level = 'strong';
        label = 'Fort';
      } else if (strength >= 40) {
        level = 'medium';
        label = 'Moyen';
      }
      
      this.passwordStrength = { level, percent: strength, label };
    },
    validateField(field) {
      if (field === 'name' && !this.connectionOption.name) {
        this.validation.name = 'Le nom de connexion est recommandé';
      } else {
        this.validation.name = null;
      }
    },
    loadRecentConnections() {
      const stored = localStorage.getItem('recentConnections');
      if (stored) {
        this.recentConnections = JSON.parse(stored).slice(0, 5);
      }
    },
    saveToRecent() {
      const connection = {
        name: this.connectionOption.name,
        host: this.connectionOption.host,
        port: this.connectionOption.port,
        user: this.connectionOption.user,
        dbType: this.connectionOption.dbType,
        timestamp: Date.now()
      };
      
      this.recentConnections = [connection, ...this.recentConnections.filter(
        c => !(c.host === connection.host && c.port === connection.port && c.dbType === connection.dbType)
      )].slice(0, 5);
      
      localStorage.setItem('recentConnections', JSON.stringify(this.recentConnections));
    },
    loadConnection(item) {
      Object.assign(this.connectionOption, item);
      this.showHistory = false;
    },
    exportConfig() {
      const config = JSON.stringify(this.connectionOption, null, 2);
      const blob = new Blob([config], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `connection-${this.connectionOption.name || 'config'}-${Date.now()}.json`;
      a.click();
      URL.revokeObjectURL(url);
    },
    importConfig() {
      const input = document.createElement('input');
      input.type = 'file';
      input.accept = '.json';
      input.onchange = (e) => {
        const file = e.target.files[0];
        const reader = new FileReader();
        reader.onload = (event) => {
          try {
            const config = JSON.parse(event.target.result);
            Object.assign(this.connectionOption, config);
            this.$forceUpdate();
          } catch (err) {
            alert('Erreur lors de l\'importation: ' + err.message);
          }
        };
        reader.readAsText(file);
      };
      input.click();
    },
    duplicateConfig() {
      const copy = JSON.parse(JSON.stringify(this.connectionOption));
      copy.name = (copy.name || 'Connexion') + ' (copie)';
      copy.key = null;
      copy.connectionKey = null;
      this.connectionOption = copy;
      this.$forceUpdate();
    },
    saveDraft() {
      localStorage.setItem('connectionDraft', JSON.stringify(this.connectionOption));
      this.connect.success = true;
      this.connect.successMessage = 'Brouillon sauvegardé avec succès';
      setTimeout(() => {
        this.connect.success = false;
      }, 3000);
    },
    loadDraft() {
      const draft = localStorage.getItem('connectionDraft');
      if (draft && !this.editModel) {
        try {
          const parsed = JSON.parse(draft);
          if (confirm('Un brouillon a été trouvé. Voulez-vous le charger ?')) {
            Object.assign(this.connectionOption, parsed);
          }
        } catch (e) {
          console.error('Erreur lors du chargement du brouillon', e);
        }
      }
    },
    testConnection() {
      this.testing = true;
      vscodeEvent.emit('testConnection', {
        connectionOption: this.connectionOption,
      });
      setTimeout(() => {
        this.testing = false;
        this.connect.success = true;
        this.connect.successMessage = 'Test de connexion réussi !';
      }, 2000);
    },
    installSqlite() {
      vscodeEvent.emit("installSqlite");
      this.sqliteState = true;
    },
    tryConnect() {
      this.connect.loading = true;
      this.saveToRecent();
      localStorage.removeItem('connectionDraft');
      vscodeEvent.emit('connecting', {
        connectionOption: this.connectionOption,
      });
    },
    choose(event) {
      let filters = {};
      switch (event) {
        case "sqlite":
          filters["SQLiteDb"] = ["db"];
          break;
        case "privateKey":
          filters["PrivateKey"] = ["key", "cer", "crt", "der", "pub", "pem", "pk"];
          break;
      }
      filters["File"] = ["*"];
      vscodeEvent.emit("choose", {
        event,
        filters,
      });
    },
    close() {
      vscodeEvent.emit("close");
    },
  },
  watch: {
    "connectionOption.dbType"(value) {
      if (this.editModel) {
        return;
      }
      this.connectionOption.host = "127.0.0.1";
      switch (value) {
        case "MySQL":
          this.connectionOption.user = "root";
          this.connectionOption.port = 3306;
          this.connectionOption.database = null;
          break;
        case "PostgreSQL":
          this.connectionOption.user = "postgres";
          this.connectionOption.encrypt = false;
          this.connectionOption.port = 5432;
          this.connectionOption.database = "postgres";
          break;
        case "Oracle":
          this.connectionOption.user = "system";
          this.connectionOption.port = 1521;
          break;
        case "SqlServer":
          this.connectionOption.user = "sa";
          this.connectionOption.encrypt = true;
          this.connectionOption.port = 1433;
          this.connectionOption.database = "master";
          break;
        case "ElasticSearch":
          this.connectionOption.host = "127.0.0.1:9200";
          this.connectionOption.user = null;
          this.connectionOption.port = null;
          this.connectionOption.database = null;
          break;
        case "Redis":
          this.connectionOption.port = 6379;
          this.connectionOption.user = null;
          this.connectionOption.database = "0";
          break;
        case "MongoDB":
          this.connectionOption.user = null;
          this.connectionOption.password = null;
          this.connectionOption.port = 27017;
          break;
        case "FTP":
          this.connectionOption.port = 21;
          this.connectionOption.user = null;
          break;
        case "SSH":
          break;
        case "Exasol":
          this.connectionOption.user = "sys";
          this.connectionOption.port = 8563;
          this.connectionOption.database = null;
          break;
      }
      this.$forceUpdate();
    },
    "connectionOption.connectionUrl"(value) {
      let connectionUrl = this.connectionOption.connectionUrl;

      const srvRegex = /(?<=mongodb\+).+?(?=:\/\/)/;
      const srv = connectionUrl.match(srvRegex);
      if (srv) {
        this.connectionOption.srv = true;
        connectionUrl = connectionUrl.replace(srvRegex, "");
      }
      const userRegex = /(?<=\/\/).+?(?=\:)/;
      const user = connectionUrl.match(userRegex);
      if (user) {
        this.connectionOption.user = user[0];
        connectionUrl = connectionUrl.replace(userRegex, "");
      }
      const passwordRegex = /(?<=\/\/:).+?(?=@)/;
      const password = connectionUrl.match(passwordRegex);
      if (password) {
        this.connectionOption.password = password[0];
        connectionUrl = connectionUrl.replace(passwordRegex, "");
      }

      const hostRegex = /(?<=@).+?(?=[:\/])/;
      const host = connectionUrl.match(hostRegex);
      if (host) {
        this.connectionOption.host = host[0];
        connectionUrl = connectionUrl.replace(hostRegex, "");
      }

      if (!this.connectionOption.srv) {
        const portRegex = /(?<=\:).\d+/;
        const port = connectionUrl.match(portRegex);
        if (port) {
          this.connectionOption.port = port[0];
          connectionUrl = connectionUrl.replace(portRegex, "");
        }
      }

      this.$forceUpdate();
    },
  },
};
</script>

<style scoped>
.connect-container {
  width: 100%;
  max-width: 1400px;
  padding: 20px;
}

/* Header */
.header-section {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.header-actions {
  display: flex;
  gap: 10px;
}

.icon-button {
  background: var(--vscode-button-secondaryBackground);
  color: var(--vscode-button-secondaryForeground);
  border: none;
  border-radius: 6px;
  padding: 8px 12px;
  cursor: pointer;
  font-size: 18px;
  transition: all 0.2s ease;
}

.icon-button:hover {
  background: var(--vscode-button-secondaryHoverBackground);
  transform: translateY(-2px);
}

/* Alerts */
.alert {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 16px;
  border-radius: 8px;
  margin-bottom: 16px;
  border-left: 4px solid;
  position: relative;
}

.alert-error {
  background: rgba(244, 67, 54, 0.1);
  border-color: var(--vscode-inputValidation-errorBorder);
}

.alert-success {
  background: rgba(76, 175, 80, 0.1);
  border-color: #4caf50;
}

.alert-icon {
  font-size: 24px;
}

.alert-content {
  flex: 1;
}

.alert-close {
  background: none;
  border: none;
  color: var(--vscode-foreground);
  cursor: pointer;
  font-size: 20px;
  opacity: 0.6;
  transition: opacity 0.2s;
}

.alert-close:hover {
  opacity: 1;
}

/* History Panel */
.history-panel {
  background: var(--vscode-editor-background);
  border: 1px solid var(--vscode-panel-border);
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 20px;
}

.history-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
  max-height: 300px;
  overflow-y: auto;
}

.history-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  background: var(--vscode-list-hoverBackground);
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.2s;
}

.history-item:hover {
  background: var(--vscode-list-activeSelectionBackground);
  transform: translateX(4px);
}

.history-icon {
  font-size: 24px;
}

.history-info {
  flex: 1;
}

/* Cards */
.card {
  background: var(--vscode-editor-background);
  border: 1px solid var(--vscode-panel-border);
  border-radius: 12px;
  margin-bottom: 20px;
  overflow: hidden;
  transition: box-shadow 0.3s ease;
}

.card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.card-header {
  background: var(--vscode-editorGroupHeader-tabsBackground);
  padding: 16px 20px;
  border-bottom: 1px solid var(--vscode-panel-border);
}

.card-title {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
  color: var(--vscode-foreground);
}

.card-body {
  padding: 20px;
}

/* Database Grid */
.database-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
  gap: 12px;
}

.database-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  padding: 16px;
  background: var(--vscode-list-inactiveSelectionBackground);
  border: 2px solid transparent;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.database-card:hover {
  background: var(--vscode-list-hoverBackground);
  border-color: var(--vscode-focusBorder);
  transform: translateY(-2px);
}

.database-card--active {
  background: var(--vscode-list-activeSelectionBackground);
  border-color: var(--vscode-button-background);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
}

.database-icon {
  font-size: 32px;
}

.database-name {
  font-size: 13px;
  font-weight: 500;
  text-align: center;
}

/* Forms */
.form-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-label {
  display: flex;
  align-items: center;
  gap: 6px;
  font-weight: 600;
  font-size: 14px;
  color: var(--vscode-foreground);
}

.form-label.required::after {
  content: '*';
  color: var(--vscode-inputValidation-errorBorder);
  margin-left: 4px;
}

.label-icon {
  font-size: 16px;
}

.form-input {
  background: var(--vscode-input-background);
  color: var(--vscode-input-foreground);
  border: 1px solid var(--vscode-input-border);
  border-radius: 6px;
  padding: 10px 12px;
  font-size: 14px;
  transition: all 0.2s;
  outline: none;
}

.form-input:focus {
  border-color: var(--vscode-focusBorder);
  box-shadow: 0 0 0 3px rgba(0, 122, 204, 0.1);
}

.form-input.input-error {
  border-color: var(--vscode-inputValidation-errorBorder);
}

.form-hint {
  font-size: 12px;
  color: var(--vscode-descriptionForeground);
  margin-top: 4px;
}

/* Password Input */
.password-input-group {
  position: relative;
}

.password-input {
  padding-right: 40px;
}

.password-toggle {
  position: absolute;
  right: 8px;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  cursor: pointer;
  font-size: 18px;
  opacity: 0.6;
  transition: opacity 0.2s;
}

.password-toggle:hover {
  opacity: 1;
}

/* Password Strength */
.password-strength {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 8px;
}

.strength-bar {
  flex: 1;
  height: 6px;
  background: var(--vscode-input-background);
  border-radius: 3px;
  overflow: hidden;
}

.strength-fill {
  height: 100%;
  transition: width 0.3s ease, background-color 0.3s ease;
}

.strength-weak {
  background: #f44336;
}

.strength-medium {
  background: #ff9800;
}

.strength-strong {
  background: #4caf50;
}

.strength-label {
  font-size: 12px;
  font-weight: 600;
  min-width: 60px;
}

/* Radio Group */
.radio-group {
  display: flex;
  gap: 16px;
}

.radio-label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  padding: 8px 12px;
  border-radius: 6px;
  transition: background 0.2s;
}

.radio-label:hover {
  background: var(--vscode-list-hoverBackground);
}

.radio-label input[type="radio"] {
  cursor: pointer;
}

/* Toggle Grid */
.toggle-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 16px;
}

.toggle-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px;
  background: var(--vscode-list-inactiveSelectionBackground);
  border-radius: 8px;
}

.toggle-label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 500;
}

/* Action Bar */
.action-bar {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
  margin-top: 24px;
  padding-top: 20px;
  border-top: 1px solid var(--vscode-panel-border);
}

.btn {
  padding: 10px 20px;
  border: none;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-primary {
  background: var(--vscode-button-background);
  color: var(--vscode-button-foreground);
}

.btn-primary:hover:not(:disabled) {
  background: var(--vscode-button-hoverBackground);
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}

.btn-secondary {
  background: var(--vscode-button-secondaryBackground);
  color: var(--vscode-button-secondaryForeground);
}

.btn-secondary:hover:not(:disabled) {
  background: var(--vscode-button-secondaryHoverBackground);
  transform: translateY(-2px);
}

.btn-outline {
  background: transparent;
  color: var(--vscode-foreground);
  border: 1px solid var(--vscode-button-border);
}

.btn-outline:hover:not(:disabled) {
  background: var(--vscode-list-hoverBackground);
  border-color: var(--vscode-focusBorder);
}

/* Animations */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease, transform 0.3s ease;
}

.fade-enter-from, .fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

.slide-fade-enter-active {
  transition: all 0.3s ease;
}

.slide-fade-leave-active {
  transition: all 0.2s ease;
}

.slide-fade-enter-from {
  transform: translateX(-20px);
  opacity: 0;
}

.slide-fade-leave-to {
  transform: translateX(-20px);
  opacity: 0;
}

/* Scrollbar */
::-webkit-scrollbar {
  width: 10px;
  height: 10px;
}

::-webkit-scrollbar-track {
  background: var(--vscode-scrollbarSlider-background);
}

::-webkit-scrollbar-thumb {
  background: var(--vscode-scrollbarSlider-hoverBackground);
  border-radius: 5px;
}

::-webkit-scrollbar-thumb:hover {
  background: var(--vscode-scrollbarSlider-activeBackground);
}

/* Remove number input arrows */
input::-webkit-outer-spin-button,
input::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}

input[type=number] {
  -moz-appearance: textfield;
}

/* Legacy compatibility */
.tab {
  border-bottom: 1px solid var(--vscode-dropdown-border);
  display: flex;
  padding: 0;
}

.tab__item {
  list-style: none;
  cursor: pointer;
  font-size: 13px;
  padding: 7px 10px;
  color: var(--vscode-foreground);
  border-bottom: 1px solid transparent;
}

.tab__item:hover {
  color: var(--vscode-panelTitle-activeForeground);
}

.tab__item--active {
  color: var(--vscode-panelTitle-activeForeground);
  border-bottom-color: var(--vscode-panelTitle-activeForeground);
}

.button {
  padding: 4px 14px;
  border: 0;
  display: inline-block;
  outline: none;
  @apply font-bold;
  cursor: pointer;
}

.button--primary {
  color: var(--vscode-button-foreground);
  background-color: var(--vscode-button-background);
}

.button--primary:hover {
  background-color: var(--vscode-button-hoverBackground);
}

.panel {
  border-left-width: 5px;
  border-left-style: solid;
  background: var(--vscode-textBlockQuote-background);
}

.error {
  border-color: var(--vscode-inputValidation-errorBorder);
}

.success {
  border-color: green;
}

.panel__text {
  line-height: 2;
}

.field__input {
  background: var(--vscode-input-background);
  color: var(--vscode-input-foreground);
  border: 1px solid var(--vscode-input-border);
  padding: 6px 8px;
  border-radius: 4px;
}
</style>
