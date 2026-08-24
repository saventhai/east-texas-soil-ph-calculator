import streamlit as st


# ============================================================
# 1. PAGE CONFIGURATION
# ============================================================

st.set_page_config(
    page_title="East Texas Soil Amendment Calculator",
    page_icon="🌱",
    layout="centered"
)


# ============================================================
# 2. TITLE
# ============================================================

st.title("🌱 East Texas Soil Amendment Calculator")

st.write(
    """
    This tool helps farmers and land managers compare their measured
    soil pH with the optimal pH range of a selected crop and estimate
    agricultural lime requirements when soil pH is below the crop range.
    """
)

st.info(
    "For reliable recommendations, use soil pH and lime requirement "
    "from a recent laboratory soil test."
)


# ============================================================
# 3. CROP pH DATABASE
# ============================================================

crop_data = {

    "Almonds": {"min_ph": 6.0, "max_ph": 7.0, "reference": "Muhammad et al., 2017"},
    "Apples": {"min_ph": 5.5, "max_ph": 7.0, "reference": "Havlin et al., 2016"},
    "Asparagus": {"min_ph": 6.0, "max_ph": 7.0, "reference": "FAO, 2006"},
    "Avocados": {"min_ph": 6.0, "max_ph": 7.0, "reference": "Havlin et al., 2016"},
    "Barley": {"min_ph": 5.5, "max_ph": 7.5, "reference": "Havlin et al., 2016"},
    "Blueberries": {"min_ph": 4.5, "max_ph": 5.5, "reference": "UCONN, 2025"},
    "Broccoli": {"min_ph": 6.0, "max_ph": 7.0, "reference": "UCONN, 2025"},
    "Buckwheat": {"min_ph": 6.0, "max_ph": 7.0, "reference": "Havlin et al., 2016"},
    "Cabbage": {"min_ph": 5.8, "max_ph": 7.5, "reference": "Havlin et al., 2016"},
    "Caneberries": {"min_ph": 5.5, "max_ph": 6.5, "reference": "Strik & Bryla, 2015"},
    "Canola": {"min_ph": 6.0, "max_ph": 7.0, "reference": "Ballagh et al., 2024"},
    "Cantaloupes": {"min_ph": 6.0, "max_ph": 6.8, "reference": "Boyhan et al., 2009"},
    "Carrots": {"min_ph": 5.5, "max_ph": 7.0, "reference": "Havlin et al., 2016"},
    "Cauliflower": {"min_ph": 6.0, "max_ph": 7.0, "reference": "Havlin et al., 2016"},
    "Celery": {"min_ph": 5.5, "max_ph": 7.0, "reference": "Havlin et al., 2016"},
    "Cherries": {"min_ph": 6.0, "max_ph": 7.0, "reference": "Havlin et al., 2016"},
    "Chick Peas": {"min_ph": 6.0, "max_ph": 7.0, "reference": "FAO, 2006"},
    "Citrus": {"min_ph": 5.5, "max_ph": 6.5, "reference": "Morgan, 2019"},
    "Corn": {"min_ph": 6.0, "max_ph": 7.0, "reference": "Havlin et al., 2016"},
    "Cotton": {"min_ph": 5.8, "max_ph": 7.0, "reference": "Havlin et al., 2016"},
    "Cranberries": {"min_ph": 4.5, "max_ph": 5.5, "reference": "Havlin et al., 2016"},
    "Cucumbers": {"min_ph": 5.5, "max_ph": 7.0, "reference": "FAO, 2006"},
    "Dry Beans": {"min_ph": 5.8, "max_ph": 7.5, "reference": "Havlin et al., 2016"},
    "Durum Wheat": {"min_ph": 6.0, "max_ph": 7.5, "reference": "Havlin et al., 2016"},
    "Flaxseed": {"min_ph": 5.5, "max_ph": 7.5, "reference": "Havlin et al., 2016"},
    "Garlic": {"min_ph": 6.0, "max_ph": 8.0, "reference": "Havlin et al., 2016"},
    "Grapes": {"min_ph": 5.5, "max_ph": 6.5, "reference": "UCONN, 2025"},
    "Honeydew Melons": {"min_ph": 6.0, "max_ph": 6.8, "reference": "Duncan & Ewing, 2015"},
    "Lentils": {"min_ph": 5.5, "max_ph": 7.0, "reference": "Pavek & McGee, 2016"},
    "Lettuce": {"min_ph": 6.0, "max_ph": 7.0, "reference": "Havlin et al., 2016"},
    "Millet": {"min_ph": 5.5, "max_ph": 7.0, "reference": "Sheahan, 2014"},
    "Mint": {"min_ph": 6.0, "max_ph": 7.0, "reference": "Havlin et al., 2016"},
    "Mustard": {"min_ph": 6.0, "max_ph": 7.5, "reference": "UCONN, 2025"},
    "Oats": {"min_ph": 5.5, "max_ph": 7.0, "reference": "FAO, 2006"},
    "Olives": {"min_ph": 6.5, "max_ph": 8.0, "reference": "Bartolucci & Dhakal, 1999"},
    "Onions": {"min_ph": 6.0, "max_ph": 7.0, "reference": "FAO, 2006"},
    "Oranges": {"min_ph": 5.8, "max_ph": 6.5, "reference": "Havlin et al., 2016"},
    "Peaches": {"min_ph": 6.0, "max_ph": 7.5, "reference": "Havlin et al., 2016"},
    "Peanuts": {"min_ph": 5.8, "max_ph": 6.5, "reference": "Havlin et al., 2016"},
    "Pears": {"min_ph": 6.0, "max_ph": 7.5, "reference": "Havlin et al., 2016"},
    "Peas": {"min_ph": 6.0, "max_ph": 7.5, "reference": "Havlin et al., 2016"},
    "Peppers": {"min_ph": 5.5, "max_ph": 6.5, "reference": "FAO, 2006"},
    "Plums": {"min_ph": 6.0, "max_ph": 7.5, "reference": "UCONN, 2025"},
    "Pomegranates": {"min_ph": 5.5, "max_ph": 7.0, "reference": "Havlin et al., 2016"},
    "Pop or Orn Corn": {"min_ph": 5.8, "max_ph": 7.0, "reference": "Havlin et al., 2016"},
    "Potatoes": {"min_ph": 4.8, "max_ph": 6.5, "reference": "UCONN, 2025"},
    "Prunes": {"min_ph": 6.0, "max_ph": 7.5, "reference": "UCONN, 2025"},
    "Pumpkins": {"min_ph": 5.5, "max_ph": 7.5, "reference": "Havlin et al., 2016"},
    "Radishes": {"min_ph": 5.8, "max_ph": 6.8, "reference": "Havlin et al., 2016"},
    "Rice": {"min_ph": 5.5, "max_ph": 7.0, "reference": "Rostini et al., 2020"},
    "Rye": {"min_ph": 5.5, "max_ph": 7.0, "reference": "FAO, 2006"},
    "Sorghum": {"min_ph": 6.0, "max_ph": 7.5, "reference": "FAO, 2006"},
    "Soybeans": {"min_ph": 5.5, "max_ph": 7.0, "reference": "FAO, 2006"},
    "Spring Wheat": {"min_ph": 6.0, "max_ph": 7.5, "reference": "FAO, 2006"},
    "Squash": {"min_ph": 6.0, "max_ph": 7.0, "reference": "Havlin et al., 2016"},
    "Strawberries": {"min_ph": 5.5, "max_ph": 6.5, "reference": "FAO, 2006"},
    "Sugarbeets": {"min_ph": 6.0, "max_ph": 7.5, "reference": "Samuel & Dines, 2023"},
    "Sugarcane": {"min_ph": 5.5, "max_ph": 7.0, "reference": "Havlin et al., 2016"},
    "Sunflower": {"min_ph": 6.0, "max_ph": 7.0, "reference": "Havlin et al., 2016"},
    "Sweet Corn": {"min_ph": 5.5, "max_ph": 7.5, "reference": "Liu & Hanlon, 2012"},
    "Sweet Potatoes": {"min_ph": 5.5, "max_ph": 6.5, "reference": "UCONN, 2025"},
    "Tobacco": {"min_ph": 5.5, "max_ph": 6.0, "reference": "FAO, 2006"},
    "Tomatoes": {"min_ph": 5.5, "max_ph": 7.5, "reference": "Havlin et al., 2016"},
    "Turnips": {"min_ph": 6.0, "max_ph": 7.5, "reference": "Havlin et al., 2016"},
    "Walnuts": {"min_ph": 6.0, "max_ph": 7.5, "reference": "Havlin et al., 2016"},
    "Watermelons": {"min_ph": 5.5, "max_ph": 6.5, "reference": "Liu & Hanlon, 2012"},
    "Winter Wheat": {"min_ph": 6.0, "max_ph": 7.5, "reference": "Havlin et al., 2016"}
}


# ============================================================
# 4. FARMER INPUTS
# ============================================================

st.header("1. Soil and Crop Information")

crop = st.selectbox(
    "Select your crop",
    options=list(crop_data.keys())
)

current_ph = st.number_input(
    "Enter your measured soil pH",
    min_value=3.0,
    max_value=9.0,
    value=5.5,
    step=0.1,
    format="%.1f"
)

acreage = st.number_input(
    "Field size (acres)",
    min_value=0.1,
    max_value=100000.0,
    value=10.0,
    step=1.0,
    format="%.1f"
)


# ============================================================
# 5. GET CROP pH RANGE
# ============================================================

min_ph = crop_data[crop]["min_ph"]
max_ph = crop_data[crop]["max_ph"]
reference = crop_data[crop]["reference"]


# ============================================================
# 6. DISPLAY CROP pH RANGE
# ============================================================

st.header("2. Crop Soil pH Assessment")

col1, col2, col3 = st.columns(3)

with col1:
    st.metric(
        "Current Soil pH",
        f"{current_ph:.1f}"
    )

with col2:
    st.metric(
        "Minimum Optimal pH",
        f"{min_ph:.1f}"
    )

with col3:
    st.metric(
        "Maximum Optimal pH",
        f"{max_ph:.1f}"
    )

st.write(
    f"Optimal soil pH range for **{crop}**: "
    f"**{min_ph:.1f}–{max_ph:.1f}**"
)

st.caption(
    f"Reference: {reference}"
)


# ============================================================
# 7. DETERMINE SOIL pH STATUS
# ============================================================

if current_ph < min_ph:

    ph_difference = min_ph - current_ph

    st.warning(
        f"Your soil pH is {ph_difference:.1f} pH units below "
        f"the optimal range for {crop}. "
        "A lime application may be needed."
    )

    lime_needed = True
    ph_status = "Below optimal range"

elif min_ph <= current_ph <= max_ph:

    st.success(
        f"Your soil pH ({current_ph:.1f}) is within the "
        f"optimal range for {crop} ({min_ph:.1f}–{max_ph:.1f}). "
        "No lime application is indicated based on soil pH."
    )

    lime_needed = False
    ph_status = "Within optimal range"

else:

    st.warning(
        f"Your soil pH ({current_ph:.1f}) is above the "
        f"optimal range for {crop} ({min_ph:.1f}–{max_ph:.1f}). "
        "Do not apply lime based on soil pH."
    )

    lime_needed = False
    ph_status = "Above optimal range"


st.write(f"**Soil pH status:** {ph_status}")


# ============================================================
# 8. LIME CALCULATOR
# ============================================================

if lime_needed:

    st.header("3. Lime Requirement")

    st.info(
        "Soil pH alone cannot determine the exact lime application "
        "rate because soils differ in buffering capacity. "
        "Enter the lime recommendation from your laboratory soil-test report."
    )

    lab_lime_rate = st.number_input(
        "Laboratory lime recommendation (tons/acre)",
        min_value=0.0,
        max_value=20.0,
        value=1.0,
        step=0.1,
        format="%.2f"
    )

    ecce = st.number_input(
        "Lime ECCE (%)",
        min_value=1.0,
        max_value=100.0,
        value=90.0,
        step=1.0,
        format="%.0f"
    )

    if st.button(
        "Calculate Lime Requirement",
        type="primary"
    ):

        adjusted_lime_rate = (
            lab_lime_rate /
            (ecce / 100)
        )

        total_lime = (
            adjusted_lime_rate *
            acreage
        )

        st.header("🌱 Lime Recommendation")

        result1, result2 = st.columns(2)

        with result1:
            st.metric(
                "Application Rate",
                f"{adjusted_lime_rate:.2f} tons/acre"
            )

        with result2:
            st.metric(
                "Total Lime Required",
                f"{total_lime:.1f} tons"
            )

        st.subheader("Calculation Summary")

        st.write(
            f"""
            **Crop:** {crop}

            **Current soil pH:** {current_ph:.1f}

            **Optimal crop pH range:** {min_ph:.1f}–{max_ph:.1f}

            **Field size:** {acreage:.1f} acres

            **Laboratory lime recommendation:** {lab_lime_rate:.2f} tons/acre

            **Lime ECCE:** {ecce:.0f}%
            """
        )

        st.subheader("How was the lime rate calculated?")

        st.latex(
            r"\text{Adjusted Lime Rate} = "
            r"\frac{\text{Laboratory Lime Recommendation}}{\text{ECCE}/100}"
        )

        st.write(
            f"""
            **{lab_lime_rate:.2f} ÷ ({ecce:.0f}/100)
            = {adjusted_lime_rate:.2f} tons/acre**
            """
        )

        st.latex(
            r"\text{Total Lime} = "
            r"\text{Adjusted Lime Rate} \times \text{Field Area}"
        )

        st.write(
            f"""
            **{adjusted_lime_rate:.2f} × {acreage:.1f}
            = {total_lime:.1f} tons**
            """
        )

        st.success(
            f"For this {acreage:.1f}-acre field, approximately "
            f"{adjusted_lime_rate:.2f} tons of lime per acre "
            f"would be applied, requiring approximately "
            f"{total_lime:.1f} tons of lime material in total."
        )


# ============================================================
# 9. MESSAGE WHEN pH IS ALREADY OPTIMAL
# ============================================================

if min_ph <= current_ph <= max_ph:

    st.header("3. Amendment Recommendation")

    st.success(
        f"No lime application is indicated based on soil pH because "
        f"the measured pH of {current_ph:.1f} is within the optimal "
        f"range for {crop}."
    )


# ============================================================
# 10. MESSAGE WHEN pH IS ABOVE OPTIMAL RANGE
# ============================================================

if current_ph > max_ph:

    st.header("3. Amendment Recommendation")

    st.warning(
        "The soil pH is above the optimal crop range. "
        "Adding agricultural lime would raise pH further and is not recommended."
    )

    st.info(
        "A high soil pH does not automatically mean gypsum is needed. "
        "Additional soil-test information is required to determine whether "
        "a sodicity or calcium-related problem exists."
    )


# ============================================================
# 11. GYPSUM INFORMATION
# ============================================================

st.divider()

st.header("🪨 Gypsum Assessment")

st.write(
    """
    Agricultural lime and gypsum have different purposes.

    **Agricultural lime**
    is primarily used to neutralize soil acidity and increase soil pH.

    **Gypsum**
    does not normally raise soil pH substantially and should not be
    recommended from soil pH alone.
    """
)

with st.expander(
    "What information is needed for a gypsum calculator?"
):

    st.write(
        """
        A separate gypsum calculator may require:

        - Exchangeable Sodium Percentage (ESP)
        - Cation Exchange Capacity (CEC)
        - Exchangeable sodium
        - Target ESP
        - Soil depth
        - Bulk density
        - Gypsum purity
        - Irrigation water quality
        - Leaching conditions
        """
    )


# ============================================================
# 12. DISCLAIMER
# ============================================================

st.divider()

st.header("Important Information")

st.caption(
    """
    This application is intended as an educational and Extension
    decision-support tool. Optimal crop pH ranges are based on the
    cited literature supplied with the crop database. Soil pH alone
    does not determine an exact lime requirement. Final amendment
    applications should be based on representative soil sampling,
    appropriate laboratory analyses, crop requirements, and local
    Extension recommendations.
    """
)
