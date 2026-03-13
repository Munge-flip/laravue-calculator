<template>
    <div class="flex items-center justify-center min-h-screen bg-gray-100">
        <div class="bg-gray-300 p-6 border-2 border-gray-600 shadow-xl w-80">
            <!-- Display -->
            <div
                :class="['border border-gray-400 p-4 mb-4 text-right text-3xl font-mono h-16 flex items-center justify-end overflow-hidden transition-colors duration-100', 
                         isCalculating ? 'bg-green-100' : 'bg-white']"
            >
                {{ current || "0" }}
            </div>

            <!-- Buttons Grid -->
            <div class="grid grid-cols-4 gap-2">
                <!-- Row 1 -->
                <NumberButton value="1" @select="append" />
                <NumberButton value="2" @select="append" />
                <NumberButton value="3" @select="append" />
                <button
                    :class="['border border-gray-400 p-4 text-xl font-bold transition-all active:scale-95 select-none', 
                             operator === '+' ? 'bg-yellow-400 shadow-inner' : 'bg-white hover:bg-gray-100']"
                    @click="setOperator('+')"
                >
                    +
                </button>

                <!-- Row 2 -->
                <NumberButton value="4" @select="append" />
                <NumberButton value="5" @select="append" />
                <NumberButton value="6" @select="append" />
                <button
                    :class="['border border-gray-400 p-4 text-xl font-bold transition-all active:scale-95 select-none', 
                             operator === '-' ? 'bg-yellow-400 shadow-inner' : 'bg-white hover:bg-gray-100']"
                    @click="setOperator('-')"
                >
                    -
                </button>

                <!-- Row 3 -->
                <NumberButton value="7" @select="append" />
                <NumberButton value="8" @select="append" />
                <NumberButton value="9" @select="append" />
                <button
                    :class="['border border-gray-400 p-4 text-xl font-bold transition-all active:scale-95 select-none', 
                             operator === '*' ? 'bg-yellow-400 shadow-inner' : 'bg-white hover:bg-gray-100']"
                    @click="setOperator('*')"
                >
                    x
                </button>

                <!-- Row 4 -->
                <NumberButton value="0" @select="append" />
                <button
                    class="col-span-2 bg-white border border-gray-400 p-4 text-xl font-bold hover:bg-gray-100 active:bg-gray-300 active:scale-95 transition-all select-none"
                    @click="calculate"
                >
                    =
                </button>
                <button
                    :class="['border border-gray-400 p-4 text-xl font-bold transition-all active:scale-95 select-none', 
                             operator === '/' ? 'bg-yellow-400 shadow-inner' : 'bg-white hover:bg-gray-100']"
                    @click="setOperator('/')"
                >
                    /
                </button>
            </div>

            <button
                class="mt-4 w-full bg-red-100 border border-red-400 p-2 text-sm font-bold hover:bg-red-200 active:bg-red-300 transition-colors"
                @click="clear"
            >
                CLEAR
            </button>
        </div>
    </div>
</template>

<script setup>
import { ref } from "vue";
import NumberButton from "./NumberButton.vue";

const current = ref("");
const previous = ref(null);
const operator = ref(null);
const operatorClicked = ref(false);
const isCalculating = ref(false);

const clear = () => {
    previous.value = null;
    operator.value = null;
    operatorClicked.value = false;
    current.value = "";
};

const append = (number) => {
    if (operatorClicked.value) {
        current.value = "";
        operatorClicked.value = false;
    }
    current.value = `${current.value}${number}`;
};

const setOperator = (op) => {
    if (current.value === "") return;
    if (previous.value !== null && !operatorClicked.value) {
        calculate();
    }
    operator.value = op;
    previous.value = current.value;
    operatorClicked.value = true;
};

const calculate = () => {
    if (operator.value === null || previous.value === null || current.value === "") return;

    const prev = parseFloat(previous.value);
    const curr = parseFloat(current.value);
    let result = 0;

    switch (operator.value) {
        case "+":
            result = prev + curr;
            break;
        case "-":
            result = prev - curr;
            break;
        case "*":
            result = prev * curr;
            break;
        case "/":
            result = prev / curr;
            break;
    }

    // Flash animation
    isCalculating.value = true;
    setTimeout(() => {
        isCalculating.value = false;
    }, 100);

    current.value = String(result);
    previous.value = null;
    operator.value = null;
    operatorClicked.value = false;
};
</script>
