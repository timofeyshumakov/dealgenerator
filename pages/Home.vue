<template>
  <v-app>
    <v-app-bar app color="primary" dark>
      <v-toolbar-title>Создание сделок</v-toolbar-title>
    </v-app-bar>

    <v-main>
      <v-container>
      <v-expansion-panels>
        <v-expansion-panel>
         <v-expansion-panel-title>Выбрать ЦА из базы спонсоров</v-expansion-panel-title>
          <v-expansion-panel-text>
              <v-form @submit.prevent="createDeals">
                <v-row>
                  <v-col cols="12">
                    <v-combobox
                      v-model="selectedEvent"
                      :items="mer"
                      item-title="title"
                      item-value="id"
                      label="Выберите мероприятия"
                      chips
                      variant="outlined"
                    ></v-combobox>
                  </v-col>
                </v-row>
                <!-- Выбор мероприятий -->
                <v-row>
                  <v-col cols="12">
                    <v-combobox
                      v-model="selectedEvents"
                      :items="events"
                      item-title="NAME"
                      item-value="ID"
                      label="Выберите целевую аудиторию"
                      multiple
                      chips
                      variant="outlined"
                      :rules="[v => v.length > 0 || 'Выберите хотя бы одну целевую аудиторию']"
                    ></v-combobox>
                  </v-col>
                </v-row>

                <!-- Выбор городов 
                <v-row>
                  <v-col cols="12">
                    <v-combobox
                      v-model="selectedCities"
                      :items="cities"
                      item-title="title"
                      item-value="id"
                      label="Выберите город"
                      chips
                      variant="outlined"
                    ></v-combobox>
                  </v-col>
                </v-row>
                -->
                <!-- Кнопка создания -->
                <v-row>
                  <v-col cols="12">
                    <v-btn 
                      type="submit" 
                      color="primary" 
                      large 
                      :loading="loading"
                      :disabled="loading"
                    >
                      Создать сделки
                    </v-btn>
                  </v-col>
                </v-row>
              </v-form>
          </v-expansion-panel-text>
        </v-expansion-panel>
        <v-expansion-panel>
         <v-expansion-panel-title>Выбрать спонсора вручную</v-expansion-panel-title>
          <v-expansion-panel-text>
            <!-- Форма для выбора компаний вручную -->
            <v-form @submit.prevent="createDealsManual">
              <v-row>
                  <v-col cols="12">
                    <v-combobox
                      v-model="selectedEvents"
                      :items="events"
                      item-title="NAME"
                      item-value="ID"
                      label="Выберите целевую аудиторию"
                      multiple
                      chips
                      variant="outlined"
                      :rules="[v => v.length > 0 || 'Выберите хотя бы одну целевую аудиторию']"
                    ></v-combobox>
                  </v-col>
              </v-row>
              <!-- Выбор мероприятий -->
              <v-row>
                <v-col cols="12">
                  <v-combobox
                    v-model="selectedEventManual"
                    :items="mer"
                    item-title="title"
                    item-value="id"
                    label="Выберите мероприятия"
                    chips
                    variant="outlined"
                  ></v-combobox>
                </v-col>
              </v-row>
              
              <!-- Выбор компаний -->
              <v-row>
                <v-col cols="12">
                  <v-combobox
                    v-model="selectedCompanies"
                    :items="companies"
                    item-title="TITLE"
                    item-value="ID"
                    label="Выберите компании"
                    multiple
                    chips
                    variant="outlined"
                    :rules="[v => v.length > 0 || 'Выберите хотя бы одну компанию']"
                  ></v-combobox>
                </v-col>
              </v-row>

              <!-- Выбор городов
              <v-row>
                <v-col cols="12">
                  <v-combobox
                    v-model="selectedCitiesManual"
                    :items="cities"
                    item-title="title"
                    item-value="id"
                    label="Выберите город"
                    chips
                    variant="outlined"
                  ></v-combobox>
                </v-col>
              </v-row>
              -->
              <!-- Кнопка создания -->
              <v-row>
                <v-col cols="12">
                  <v-btn 
                    type="submit" 
                    color="primary" 
                    large 
                    :loading="loadingManual"
                    :disabled="loadingManual"
                  >
                    Создать сделки
                  </v-btn>
                </v-col>
              </v-row>
            </v-form>
          </v-expansion-panel-text>
        </v-expansion-panel>
      </v-expansion-panels>
        <!-- Форма создания сделок -->


        <!-- Прогресс бар -->
        <v-card v-if="loading || loadingManual" class="pa-4 mb-6">
          <v-card-title>Создание сделок</v-card-title>
          <v-card-text>
            <v-progress-linear
              indeterminate
              color="primary"
              class="mb-4"
            ></v-progress-linear>
            <div>Создано: {{ createdDealsCount }} из {{ totalDealsToCreate }}</div>
          </v-card-text>
        </v-card>

        <!-- Таблица несозданных сделок -->
        <v-card v-if="failedDeals.length > 0" class="pa-4">
          <v-card-title class="error--text">
            Не удалось создать сделки ({{ failedDeals.length }})
          </v-card-title>
          
          <v-data-table
            :headers="failedDealsHeaders"
            :items="failedDeals"
            :items-per-page="10"
            class="elevation-1"
          >
          </v-data-table>
        </v-card>
        <v-dialog v-model="completionDialog" max-width="500px" persistent>
      <v-card>
        <v-card-title class="headline success white--text">
          <v-icon color="white" class="mr-2">mdi-check-circle</v-icon>
          Генерация завершена
        </v-card-title>
        
        <v-card-text class="pt-4">
          <div class="text-center">
            <v-icon color="success" size="64" class="mb-4">mdi-check-circle-outline</v-icon>
            <p class="text-h6 mb-2">Успешно создано сделок: {{ createdDealsCount }}</p>
            <p class="text-body-1" v-if="failedDeals.length > 0">
              Не удалось создать: {{ failedDeals.length }}
            </p>
            <p class="text-body-2 text-medium-emphasis mt-2">
              {{ completionMessage }}
            </p>
          </div>
        </v-card-text>

        <v-card-actions>
          <v-spacer></v-spacer>
          <v-btn 
            color="primary" 
            @click="closeCompletionDialog"
            variant="flat"
          >
            Закрыть
          </v-btn>
          <v-btn 
            v-if="failedDeals.length > 0"
            color="secondary" 
            @click="exportFailedDeals"
            variant="outlined"
          >
            Экспорт ошибок
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
    <v-snackbar v-model="snackbar.show" :color="snackbar.color" timeout="3000" location="top">
      {{ snackbar.message }}
    </v-snackbar>
      </v-container>
    </v-main>
  </v-app>
</template>

<script>
import { callApi, getListElements } from '../functions/callApi';
export default {
  name: 'DealCreatorApp',
  data() {
    return {
      // Данные формы
      dealTitle: '',
      dealAmount: 0,
      selectedEvents: [],
      selectedEvent: [],
      selectedCities: [],
      
      // Данные для формы ручного выбора
      selectedEventManual: [],
      selectedCompanies: [],
      selectedCitiesManual: [],
      
      // Данные для выпадающих списков
      events: [],
      cities: [],
      mer: [],
      companies: [],
      
      // Состояние загрузки
      loading: false,
      loadingManual: false,
      createdDealsCount: 0,
      totalDealsToCreate: 0,
      completionDialog: false,
      completionMessage: '',
      // Неудачные сделки
      failedDeals: [],
      failedDealsHeaders: [
        { text: 'Название', value: 'title' },
        { text: 'Город', value: 'city' },
        { text: 'Мероприятие', value: 'event' },
        { text: 'Ошибка', value: 'error' },
        { text: 'Действия', value: 'actions', sortable: false }
      ],
      
      // Уведомления
      snackbar: {
        show: false,
        message: '',
        color: 'success'
      }
    };
  },
  async mounted() {
    this.events = await getListElements(216, {}, ["ID", "NAME"]);

    this.cities = await new Promise((resolve) => {
    BX24.callMethod(
      'crm.item.list',
      {
        entityTypeId: 1094,
        order: { id: 'DESC' },
      },
      (result) => {
        if (result.error()) {
          console.error(result.error());
          return;
        }
        resolve(result.data().items);
      }
    );
  });

    this.mer = await new Promise((resolve) => {
    BX24.callMethod(
      'crm.item.list',
      {
        entityTypeId: 1052,
        order: { id: 'DESC' },
      },
      (result) => {
        if (result.error()) {
          console.error(result.error());
          return;
        }
        resolve(result.data().items);
      }
    );
  });

  },
  methods: {
    async createDeals() {
  if(this.selectedEvents.length === 0){
    return;
  }

  let answerData = [];
  let author = 0;
  
  await new Promise((resolve) => {
    BX24.callMethod(
      "user.current",
      {},
      function(result) {
        if(result.error())
          console.error(result.error());
        else
          author = result.data();
        resolve();
      }
    );
  });

  this.loading = true;
  this.failedDeals = [];
  this.createdDealsCount = 0;
  
  try {
    // Получаем компании с выбранными целевыми аудиториями
    const companies = await callApi("crm.company.list", 
      {'UF_CRM_1753364407': this.selectedEvents.map(item => item.ID)}, 
      ["ID", "TITLE", "UF_CRM_1753364407", "UF_CRM_1753364801"]
    );
    
    this.totalDealsToCreate = companies.length;
    
    const maxTotal = 50;
    let resultData = [];
    let requests = [];
    let cmd = {};
    
    // Получаем контакты для каждой компании
    for (let i = 0; i < companies.length; i++) {
      const key = `cmd${i}`;
      cmd[key] = {
        method: "crm.company.contact.items.get",
        params: { id: companies[i].ID }
      };
      
      if ((i + 1) % maxTotal === 0 || i + 1 === companies.length) {
        const batchLength = (i + 1) % maxTotal === 0 ? maxTotal : companies.length % maxTotal;
        
        await new Promise((resolve) => {
          // @ts-ignore
          BX24.callBatch(cmd, (res) => {
            for (let r = i - batchLength + 1; r < i + 1; r++) {
              const key = `cmd${r}`;
              const data = res[key].data();
              const data2 = data.items ? data.items : data;
              resultData.push(data2);
            }
            requests = resultData;
            cmd = {};
            resolve();
          });
        });
        
        const results = [];
        
        if(requests.filter(subArr => Array.isArray(subArr) && subArr.length > 0).length > 0){
          // Получаем контакты с фильтрацией по городам и целевым аудиториям
          for (let r = 0; r < requests.length; r++) {
            const key = `cmd${r}`;
            const value = {
              method: "crm.contact.list",
              params: {
                filter: {
                  'ID': requests[r].map(item => item.CONTACT_ID),
                  'UF_CRM_1753083765': this.selectedCities.map(item => item.id),
                  'UF_CRM_1753364801': this.selectedEvents.map(item => item.ID),
                },
                select: ["ID"]
              }
            };
            cmd[key] = value;
          }
          
          const firstBatchResult = await new Promise((resolve) => {
            const resultData = [];
            // @ts-ignore
            BX24.callBatch(cmd, (res) => {
              for (let r = 0; r < requests.length; r++) {
                const key = `cmd${r}`;
                const data = res[key]?.data();
                const data2 = data?.items ? data.items : data || [];
                resultData.push(data2);
              }
              resolve(resultData);
            });
          });
          
          cmd = {};
          
          // Получаем контакты без целевой аудитории
          for (let r = 0; r < requests.length; r++) {
            const key = `cmd${r}`;
            const value = {
              method: "crm.contact.list",
              params: {
                filter: {
                  'ID': requests[r].map(item => item.CONTACT_ID),
                  'UF_CRM_1753083765': this.selectedCities.map(item => item.id),
                  '=UF_CRM_1753364801': "",
                },
                select: ["ID"]
              }
            };
            cmd[key] = value;
          }
          
          const secondBatchResult = await new Promise((resolve) => {
            const resultData = [];
            // @ts-ignore
            BX24.callBatch(cmd, (res) => {
              for (let r = 0; r < requests.length; r++) {
                const key = `cmd${r}`;
                const data = res[key]?.data();
                const data2 = data?.items ? data.items : data || [];
                resultData.push(data2);
              }
              resolve(resultData);
            });
          });
          
          // Объединяем результаты
          for (let i = 0; i < firstBatchResult.length; i++) {
            results.push(firstBatchResult[i].concat(secondBatchResult[i]));
          }
        }
        
        // Создаем сделки
        cmd = {};
        
        for (let r = 0; r < results.length; r++) {
          const key = `cmd${r}`;
          const index = i + r - batchLength + 1;
          const company = companies[index];
          
          // ФИЛЬТРУЕМ ЦЕЛЕВЫЕ АУДИТОРИИ: берем только те, которые есть в компании
          let companyTargetAudiences = [];
          if (company.UF_CRM_1753364407) {
            // Преобразуем UF_CRM_1753364407 в массив чисел
            let companyAudienceIds = [];
            
            if (Array.isArray(company.UF_CRM_1753364407)) {
              companyAudienceIds = company.UF_CRM_1753364407.map(id => Number(id));
            } else if (typeof company.UF_CRM_1753364407 === 'string') {
              // Если это строка, разделяем по запятой
              companyAudienceIds = company.UF_CRM_1753364407.split(',').map(id => Number(id.trim())).filter(id => !isNaN(id));
            } else if (company.UF_CRM_1753364407) {
              companyAudienceIds = [Number(company.UF_CRM_1753364407)];
            }
            
            // Фильтруем выбранные целевые аудитории по тем, что есть в компании
            companyTargetAudiences = this.selectedEvents.filter(event => 
              companyAudienceIds.includes(Number(event.ID))
            );
          }
          
          // Если в компании нет ни одной из выбранных ЦА, пропускаем создание сделки
          if (companyTargetAudiences.length === 0) {
            console.log(`Компания ${company.TITLE} не содержит выбранных целевых аудиторий. Пропускаем.`);
            continue;
          }
          
          const value = {
            method: "crm.deal.add",
            params: {
              fields: {
                "TITLE": company.TITLE,
                "ASSIGNED_BY_ID": author.ID,
                "STAGE_ID": "C32:NEW",
                "CATEGORY_ID": "32",
                "CONTACT_IDS": results && results.length > 0 ? results[r].map(item => +item.ID) : null,
                "COMPANY_ID": company.ID,
                "UF_CRM_1742797326": this.selectedEvent.id,
                "UF_CRM_1754290331": results && results.length > 0 ? results[r].map(item => +item.ID) : null,
                'UF_CRM_1755867109691': this.selectedEvent.ufCrm38_1751875905992,
                'UF_CRM_1745308616558': this.selectedEvent.ufCrm38_1745307580193,
                'UF_CRM_1755869361': this.selectedEvent.ufCrm38_1753082280,
                // ИСПРАВЛЕНИЕ: Добавляем только те ЦА, которые есть в компании
                'UF_CRM_1754897181': companyTargetAudiences.map(item => item.ID),
                'UF_CRM_1753365812': companyTargetAudiences.map(item => item.ID),
                'UF_CRM_1745308628574': this.selectedEvent.ufCrm38_1745221903440,
                'UF_CRM_1745995876': this.selectedEvent.ufCrm38_1750326807,
              }
            }
          };
          
          cmd[key] = value;
        }
        
        // Выполняем создание сделок
        if (Object.keys(cmd).length > 0) {
          const batchResult = await new Promise((resolve) => {
            // @ts-ignore
            BX24.callBatch(cmd, (res) => {
              resolve(Object.values(res).map(item => item.answer.result));
            });
          });
          
          answerData.push(...batchResult);
          
          if(this.createdDealsCount < this.totalDealsToCreate){
            await new Promise(resolve => setTimeout(resolve, 700));
          }
          
          this.createdDealsCount += Object.keys(cmd).length;
        }
        
        cmd = {};
        resultData = [];
        requests = [];
      }
    }

    // Обновляем информацию о созданных сделках в мероприятии
    const startAddedDeals = await new Promise((resolve) => {
      BX24.callMethod(
        "crm.item.get",
        {
          entityTypeId: 1052,
          id: this.selectedEvent.id,
        }, 
        (res) => {
          resolve(res.answer.result.item.ufCrm38AddedDeals);
        }
      );
    });

    await BX24.callMethod(
      "crm.item.update",
      {
        entityTypeId: 1052,
        id: this.selectedEvent.id,
        fields: {
          ufCrm38_AddedDeals: `${startAddedDeals} / ${answerData.join(', ')}`
        }
      }
    );

    // Добавляем комментарий
    await BX24.callMethod(
      "crm.timeline.comment.add",
      {
        fields: {
          "ENTITY_ID": this.selectedEvent.id,
          "ENTITY_TYPE": "dynamic_1052",
          "COMMENT": `✅ ${author.LAST_NAME ? author.LAST_NAME : ""} ${author.NAME ? author.NAME : ""} ${author.SECOND_NAME ? author.SECOND_NAME : ""} взял в работу ЦА: "${this.selectedEvents.map(item => item.NAME).join('", "')}"`,
          "AUTHOR_ID": author.ID,
        }
      }
    );
    
    this.showCompletionDialog('Сделки успешно созданы');
  } catch (error) {
    this.showSnackbar('Ошибка при создании сделок', 'error');
    console.error('Ошибка:', error);
  } finally {
    this.loading = false;
  }
},
    showCompletionDialog(message) {
      this.completionMessage = message;
      this.completionDialog = true;
    },
    closeCompletionDialog() {
      this.completionDialog = false;
      this.completionMessage = '';
      // Опционально: сбросить выбранные значения
      // this.selectedEvents = [];
      // this.selectedCompanies = [];
      // this.selectedEvent = null;
      // this.selectedEventManual = null;
    },
    showSnackbar(message, color) {
      this.snackbar = {
        show: true,
        message,
        color
      };
    }
  }
};
</script>

<style>
.v-application {
  font-family: 'Roboto', sans-serif;
}

.v-card {
  border-radius: 8px;
}

.v-btn {
  text-transform: none;
}

.error--text {
  color: #f44336 !important;
}

.v-expansion-panel-text__wrapper{
  padding: 1rem 1.5rem;
}

.v-input__details{
  display: none;
}
.mdi-check-circle.mdi.v-icon.notranslate.v-theme--light.v-icon--size-default.text-white.mr-2{
  display: none;
}
.v-card-title.headline.success.white--text{
    display: flex;
    justify-content: center;
}
</style>