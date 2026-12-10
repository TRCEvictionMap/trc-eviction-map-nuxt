<script setup lang="ts">
import { dataTableRowsAndCols, type DataTableColumn, type DataTableRow } from "./TRC/DataTable/data-table-types";
import { useFeatureState } from "~/stores/feature-state-store";
import { useSettings } from "~/stores/settings-store";
import { useFeaturePropertiesV2 } from "~/stores/feature-properties-store-v2";
import { useMapControlsV2 } from "~/stores/map-controls-store-v2";

const emit = defineEmits<{
  "resizeX": [delta: number];
}>();

const settings = useSettings();
const controls = useMapControlsV2();
const featureProperties = useFeaturePropertiesV2();
const featureState = useFeatureState();

const flyTo = await useFlyTo();

const currentSourceHumanReadable = computed(() => controls.currentSourceHumanReadable?.toLowerCase())

function racePercentageDescription(race: string) {
  return `The percentage of the population of a given ${currentSourceHumanReadable.value} whose race is "${race}" as reported in table "P2: Hispanic or Latino, and not Hispanic or Latino by Race" published by the U.S. Census Bureau for the 2020 Decennial Census.`;
}

const columns = computed( () => {
    
    if (controls.currentSource == 'block-group') {return [
    {
      field: "id",
      width: 120,
      pinned: true,
      headerText: controls.currentSourceHumanReadable ?? "ID",
      disableSort: true,
      description: controls.currentSourceDesicription
    },
    {
      field: "n_filings",
      width: 90,
      headerText: "Filings",
      description: `The number of evictions filed against renters living in a given ${currentSourceHumanReadable.value}.`,
    },
    {
      field: "renter_count",
      width: 135,
      headerText: "Renter Count",
      description: `
        The number of renter-occupied households estimated to be in a given ${currentSourceHumanReadable.value}.
        
        This data comes from Table B25008 published by the U.S. Census Bureau as part of the 2022 American Community Survey.
      `,
    },
    {
      field: "renter_rate",
      width: 125,
      headerText: "Renter Rate",
      description: `A ratio representing the number of renter-occupied vs owner-occupied households estimated to be in a given ${currentSourceHumanReadable.value}.`,
    },
    {
      field: "poverty_rate",
      width: 135,
      headerText: "Poverty Rate",
      description: `
        Estimates of the percentage of families in a given ${currentSourceHumanReadable.value} whose income in the past 12 months was below poverty level.
      
        This data comes from Table B17010 published by the U.S. Census Bureau as part of the 2022 American Community Survey.
      `,
    },
    {
      field: "pop",
      headerText: "Population",
      width: 135
    },
    {
      field: "pct_ai",
      width: 155,
      headerText: "American Indian",
      headerTitle: "Percent American Indian",
      description: racePercentageDescription("American Indian and Alaska Native alone"),
    },
    {
      field: "pct_as",
      width: 80,
      headerText: "Asian",
      headerTitle: "Percent Asian",
      description: racePercentageDescription("Asian alone"),
    },
    {
      width: 80,
      field: "pct_bl",
      headerText: "Black",
      headerTitle: "Percent Black",
      description: racePercentageDescription("Black or African American alone"),
    },
    {
      width: 160,
      field: "pct_hl",
      headerText: "Hispanic or Latino",
      description: racePercentageDescription("Hispanic or Latino"),
    },
    {
      width: 140,
      field: "pct_multi",
      headerText: "Multiple Races",
      headerTitle: "Percent Multiple Races",
      description: racePercentageDescription("Two or more races"),
    },
    {
      width: 80,
      field: "pct_other",
      headerText: "Other",
      headerTitle: "Percent Other",
      description: racePercentageDescription("Some Other Race alone"),
    },
    {
      width: 150,
      field: "pct_pi",
      headerText: "Pacific Islander",
      headerTitle: "Percent Pacific Islander",
      description: racePercentageDescription("Native Hawaiian and Other Pacific Islander alone"),
    },
    {
      width: 80,
      field: "pct_wh",
      headerText: "White",
      headerTitle: "Percent White",
      description: racePercentageDescription("White alone"),
    },
    {
      width: 600,
      field: "district",
      headerText: "School Districts",
      headerTitle: "School Districts",
      description: "School districts that overlap with this block group"
    }
  ]}
  else {
    return [
      {
      field: "district",
      width: 260,
      pinned: true,
      headerText: "School District",
      disableSort: true,
      description: "Dane County School Districts"
    },
    {
      field: "n_filings",
      width: 90,
      headerText: "Filings",
      description: `The number of evictions filed against renters living in a given ${currentSourceHumanReadable.value}.`,
    },
    {
      field: "lea_id",
      width: 150,
      headerText: "LEA ID",
      description: "Local Education Agency Code"
    },
    {
      field: "cesa",
      width: 150,
      headerText: "CESA",
      description: "Cooperative Education Service Agency"
    },
    {
      field: "district_type",
      width: 150,
      headerText: "District Type",
      description: "The type of school district"
    }
    ]
  }
});
const rows: any = computed(
    () => {
      if (controls.currentSource == 'block-group') {
        return Object.keys(featureProperties.bgChoropleth)
        .map((featureId) => {
          const {
            bg,
            tr,
            rc: renter_count,
            rcm: renter_count_moe,
            rr: renter_rate,
            rrm: renter_rate_moe,
            pr: poverty_rate,
            prm: poverty_rate_moe,
            pop,
            pct_hl,
            pct_ai,
            pct_as,
            pct_bl,
            pct_multi,
            pct_other,
            pct_pi,
            pct_wh,
            district,
          } = featureProperties.bgChoropleth[featureId];

          return {
            id: featureId,
            fields: {
              id: {
                value: `${tr}.${bg}`,
                text: `${tr}.${bg}`,
              },
              renter_count: {
                value: renter_count,
                moe: renter_count_moe,
                srOnly: `${renter_count} plus or minus ${renter_count_moe}`
              },
              renter_rate: {
                value: renter_rate,
                text: `${renter_rate}%`,
                moe: `${renter_rate_moe}%`,
                srOnly: `${renter_rate} plus or minus ${renter_rate_moe} percent`
              },
              poverty_rate: {
                value: poverty_rate,
                text: `${poverty_rate}%`,
                moe: `${poverty_rate_moe}%`,
                srOnly: `${poverty_rate} plus or minus ${poverty_rate_moe} percent`
              },
              n_filings: {
                value: featureProperties.currentMonthRangeFilingCount[featureId].currentWindow,
              },
              pop: {
                value: pop,
              },
              pct_ai: {
                value: pct_ai,
                text: `${pct_ai}%`
              },
              pct_as: {
                value: pct_as,
                text: `${pct_as}%`
              },
              pct_bl: {
                value: pct_bl,
                text: `${pct_bl}%`
              },
              pct_hl: {
                value: pct_hl,
                text: `${pct_hl}%`,
              },
              pct_multi: {
                value: pct_multi,
                text: `${pct_multi}%`,
              },
              pct_other: {
                value: pct_other,
                text: `${pct_other}%`,
              },
              pct_pi: {
                value: pct_pi,
                text: `${pct_pi}%`,
              },
              pct_wh: {
                value: pct_wh,
                text: `${pct_wh}%`,
              },
              district: {
                value: district,
                text: district
              }
            },
          };
        })
      }
    else {
      return Object.keys(featureProperties.bgSchoolDistrictChoropleth)
      .map((featureId) => {
        const {
          district,
          lea_id,
          cesa,
          district_type
        } = featureProperties.bgSchoolDistrictChoropleth[featureId];
        return {
          id: featureId,
          fields: {
            district: {
              value: district,
              text: district
            },
            n_filings: {
              value: featureProperties.currentMonthRangeFilingCount[featureId].currentWindow,
            },
            lea_id: {
              value: lea_id,
              text: lea_id
            },
            cesa: {
              value: cesa,
              text: cesa,
            },
            district_type: {
              value: district_type,
              text: district_type
            }
          }
        }
      })
    }
    }
  );

function setColumnPin(field: string, pinned: boolean) {
  for (let i = 0; i < columns.value.length; i++) {
    if (columns.value[i].field === field) {
      columns.value[i].pinned = pinned;
      break;
    }
  }
}

</script>

<template>
  <TRCDataTable
    data-name="datatable"
    class="max-h-[calc(100%-140px)] rounded bg-white"
    :initalPageSize="20"
    :columns="columns"
    :rows="rows"
    :hoveredRow="featureState.hoveredFeature"
    v-model="featureState.selectedFeatures"
    @col:pin="({ field, pinned }) => setColumnPin(field, pinned)"
    @row:mouseleave="rowId => featureState.setFeatureState(rowId, 'isHovered', false)"
    @row:mouseover="rowId => featureState.setFeatureState(rowId, 'isHovered', 'card')"
    @rows:select="rowIds => featureState._features = rowIds"
    @flyTo="flyTo($event)" 
  />
</template>

<style>

</style>